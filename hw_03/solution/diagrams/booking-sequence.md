# Диаграмма последовательности бронирования

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Gateway as API Gateway
    participant Booking as Booking Service
    participant Hotel as Hotel Service
    participant Availability as Availability Service
    participant Payment as Payment Service
    participant Provider as Payment Provider
    participant Kafka
    participant Notification as Notification Service

    Client->>Gateway: POST /bookings (Idempotency-Key)
    Gateway->>Booking: POST /bookings (Idempotency-Key)
    Note over Booking: При повторе вернуть ту же бронь. Далее показан новый запрос.
    Booking->>Hotel: Рассчитать стоимость по тарифу, категории, датам и числу гостей
    Hotel-->>Booking: amount, currency за весь период
    Booking->>Booking: Зафиксировать amount и currency
    Booking->>Availability: POST /reservations

    alt Номер недоступен
        Availability-->>Booking: 409 Conflict
        Booking-->>Gateway: 409 Conflict
        Gateway-->>Client: 409 Conflict
    else Номер зарезервирован
        Availability-->>Booking: reservationId, expiresAt
        Booking->>Payment: POST /payments (bookingId, amount, currency)
        Payment->>Provider: Создать платёж на указанную сумму

        alt Не удалось получить ссылку на оплату
            Note over Payment,Provider: Провайдер вернул ошибку или не ответил в срок
            Payment-->>Booking: Ошибка создания платёжной ссылки
            Booking->>Availability: Освободить резерв по reservationId
            Availability-->>Booking: Released
            Booking-->>Gateway: 503 Service Unavailable
            Gateway-->>Client: 503 — не удалось получить ссылку на оплату

        else Ссылка на оплату получена
            Provider-->>Payment: paymentId, paymentUrl
            Payment-->>Booking: paymentId, paymentUrl
            Booking->>Booking: Сохранить PENDING_PAYMENT и expiresAt
            Booking-->>Gateway: 201 Created, bookingId, amount, currency, paymentUrl, expiresAt
            Gateway-->>Client: 201 Created, bookingId, amount, currency, paymentUrl, expiresAt
            Client->>Provider: Открыть страницу оплаты

            par Payment проверяет состояние платежа
                loop Пока результат неизвестен
                    Payment->>Provider: Получить статус платежа
                    Provider-->>Payment: Статус и paidAt при успешной оплате
                end
                opt Провайдер подтвердил списание
                    Payment-)Kafka: PaymentSucceeded (bookingId, paymentId, paidAt)
                end

            and Booking обрабатывает события и следит за сроком резерва
                opt Через 15 минут подтверждения ещё нет
                    Booking->>Booking: Перейти в PAYMENT_CHECK
                    Note over Booking,Availability: Резерв удерживается ещё до 2 минут
                end

                alt Своевременная оплата подтверждена, пока резерв действует
                    Kafka-)Booking: PaymentSucceeded (paidAt не позже expiresAt)
                    Booking->>Availability: Подтвердить резерв
                    Availability-->>Booking: Confirmed
                    Booking-)Kafka: BookingConfirmed
                    Kafka-)Notification: BookingConfirmed
                    Notification->>Client: Письмо о подтверждении брони

                else К 17-й минуте нет подтверждения своевременной оплаты
                    Booking->>Availability: Освободить резерв
                    Availability-->>Booking: Released
                    Booking-)Kafka: BookingExpired
                    Booking->>Payment: Отменить платёж, если он ещё не завершён
                    Kafka-)Notification: BookingExpired
                    Notification->>Client: Письмо об истечении брони

                    opt После освобождения резерва пришло подтверждение оплаты
                        Kafka-)Booking: PaymentSucceeded (bookingId, paymentId, paidAt)
                        Booking->>Payment: Вернуть средства по paymentId
                        Payment->>Provider: Оформить возврат
                        Provider-->>Payment: Возврат подтверждён
                        Payment-->>Booking: Средства возвращены
                        Booking-)Kafka: BookingRefunded
                        Kafka-)Notification: BookingRefunded
                        Notification->>Client: Письмо о возврате средств
                    end
                end
            end
        end
    end
```