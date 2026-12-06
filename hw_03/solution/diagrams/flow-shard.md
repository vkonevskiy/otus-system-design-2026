# Шардирование баз

```mermaid
flowchart TD
    Booking["Booking Service"]

    Booking -->|"1. Зарезервировать номер"| Availability["Availability Service"]
    Availability --> AKey{"В какой стране отель?"}
    AKey -->|"Россия"| ARU[("Availability DB · RU")]
    AKey -->|"Турция"| ATR[("Availability DB · TR")]

    Booking -->|"2. После успешного резерва создать платёж"| Payment["Payment Service"]
    Payment --> PKey{"В какой стране отель?"}
    PKey -->|"Россия"| PRU[("Payment DB · RU")]
    PKey -->|"Турция"| PTR[("Payment DB · TR")]

```