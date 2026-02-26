# AlkeWallet (MySQL 8) — Evaluación Módulo 3

```mermaid
erDiagram
  MONEDA {
    int currency_id PK
    string currency_name
    string currency_symbol UK
  }

  USUARIO {
    int user_id PK
    string nombre
    string correo_electronico UK
    string contrasena
    datetime created_at
    int currency_id FK
  }

  SALDO_USUARIO_MONEDA {
    int user_id PK,FK
    int currency_id PK,FK
    decimal saldo
  }

  TASA_CAMBIO {
    int rate_id PK
    int from_currency_id FK
    int to_currency_id FK
    decimal rate
    datetime updated_at
  }

  TRANSACCION {
    int transaction_id PK
    int sender_user_id FK
    int receiver_user_id FK
    int from_currency_id FK
    int to_currency_id FK
    decimal amount_from
    decimal rate_used
    decimal amount_to
    datetime transaction_date
  }

  MONEDA ||--o{ USUARIO : "preferred"
  USUARIO ||--o{ SALDO_USUARIO_MONEDA : "tiene"
  MONEDA ||--o{ SALDO_USUARIO_MONEDA : "en"

  MONEDA ||--o{ TASA_CAMBIO : "from"
  MONEDA ||--o{ TASA_CAMBIO : "to_currency"

  USUARIO ||--o{ TRANSACCION : "envia"
  USUARIO ||--o{ TRANSACCION : "recibe"
  MONEDA ||--o{ TRANSACCION : "moneda_origen"
  MONEDA ||--o{ TRANSACCION : "moneda_destino"
```
