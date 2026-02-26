# AlkeWallet (MySQL 8) — Evaluación Módulo 3

Implementación de una base de datos relacional para un sistema de billetera digital (AlkeWallet) desarrollada en MySQL 8 utilizando el motor InnoDB. El diseño incluye manejo de múltiples monedas, registro de tasas de conversión y operaciones de transferencia con control transaccional.

La lógica principal del modelo establece que en cada transferencia la moneda de destino corresponde siempre a la moneda configurada como preferida por el usuario receptor, incluso si el remitente realiza el envío en una moneda distinta.

# Alcance y premisas

Cada usuario selecciona una moneda principal que se almacena en usuario.currency_id.

Los saldos se gestionan por usuario y tipo de moneda, mediante la tabla saldo_usuario_moneda, permitiendo trabajar con múltiples monedas.

Las conversiones entre monedas se obtienen desde la tabla tasa_cambio, utilizando la relación from_currency_id → to_currency_id.

Todas las operaciones de transferencia quedan registradas en transaccion, donde se guardan los montos involucrados y la tasa utilizada para la conversión (rate_used, amount_to

# Tablas

moneda: lista de las monedas disponibles en el sistema, asegurando que el campo currency_symbol no se repita.

usuario: almacena la información de los usuarios e incluye la moneda que cada uno tiene configurada como preferida (currency_id).

saldo_usuario_moneda: guarda el saldo asociado a cada combinación de usuario y moneda, utilizando una clave primaria compuesta (user_id, currency_id).

tasa_cambio: contiene los valores de conversión entre pares de monedas (from_currency_id, to_currency_id) con una restricción que evita duplicados.

transaccion: registra cada transferencia realizada, incluyendo moneda de origen, moneda de destino, tasa aplicada y montos resultantes.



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
# Requisitos
- MySQL 8.x
- MySQL (u otro cliente SQL)

# Comandos útiles para evidencias
Estos comandos están incluidos al final del script (o son consistentes con él) y sirven para capturas:

- `SHOW DATABASES;`
- `SHOW TABLES;`
- `DESCRIBE usuario;` (y otras tablas)
- `SHOW CREATE TABLE usuario;`
- `SHOW CREATE TABLE transaccion;`

# Autor

Christian Esteban Valeria Morano
