# Transaction Execution API

REST API para ejecutar transacciones financieras `CREDIT` y `DEBIT` contra un proveedor externo, persistir su resultado y consultar el historial.

> **Nota:** esta API no administra cuentas ni saldos. La validación y actualización del saldo son responsabilidad del proveedor externo.

## Tech Stack

NestJS + TypeScript · PostgreSQL + TypeORM · class-validator · Axios · Swagger / OpenAPI · Jest · Docker Compose

Arquitectura hexagonal (ports / adapters).

---

## Architecture

El proyecto usa una **arquitectura hexagonal** para mantener aislada la lógica de negocio de frameworks e infraestructura.

```text
src/
├── common/                  config, filtros, interceptors
└── transactions/
    ├── domain/              entidad, invariantes, errores, puerto del repositorio
    ├── application/         casos de uso + ProviderPort
    └── infrastructure/
        ├── http/            controller, DTOs, mapper
        ├── persistence/     TypeORM + cursor keyset
        └── provider/        adapter HTTP + circuit breaker
```

---



# Getting Started



## Option 1 — Docker Compose

La forma recomendada de ejecutar el proyecto:

```bash
docker compose up --build
```


| Servicio      | URL                                                                                    |
| ------------- | -------------------------------------------------------------------------------------- |
| API           | [http://localhost:3000](http://localhost:3000)                                         |
| Swagger UI    | [http://localhost:3000/docs](http://localhost:3000/docs)                               |
| Mock provider | [http://localhost:3001/provider/v1/execute](http://localhost:3001/provider/v1/execute) |
| PostgreSQL    | localhost:5432                                                                         |


---



## Option 2 — Local (sin Docker)

```bash
cp .env.example .env      # ajusta DATABASE_URL si hace falta
npm install
```

Requiere un Postgres accesible en la `DATABASE_URL` configurada.

En una terminal, el proveedor simulado:

```bash
npm run start:mock        # :3001
```

En otra, la API:

```bash
npm run start:dev         # :3000
```

---



# Checklist

- [x] **Tests** — unitarios de dominio, casos de uso, adapter HTTP y circuit breaker; e2e contra `AppModule` real.
- [x] **Circuit breaker** — simulado in-memory alrededor del adapter HTTP (5 fallos técnicos → abre 10s → half-open). Evita una librería extra en el challenge. En producción lo ideal es una librería con ajuste fino y estado compartido entre réplicas.
- [x] **Idempotencia** — header opcional `Idempotency-Key`. Se dejó opcional para no cambiar el body del enunciado. En producción debería ser **obligatoria**.
- [x] **Paginación** — cursor (`cursor`, `limit`, `nextCursor`) en lugar de `page` / `limit`. Escala mejor con millones de registros: no usa `OFFSET` ni un `COUNT(*)` del filtro entero.
- [x] **Retry y timeout** — hasta 3 intentos con backoff exponencial + jitter; timeout de 3s por intento (`PROVIDER_TIMEOUT_MS`). Solo timeout / red / `5xx`. Un `4xx` de negocio no se reintenta.
- [x] **Mock del proveedor** — app Nest aparte en `:3001`.
- [x] **PostgreSQL** — soporta miles de peticiones concurrentes; índices en `account_id`, `status`, `type` y `(created_at, id)`.
- [x] **Montos en** `DECIMAL(18,2)` — evita errores de floating point en la base. En JSON salen como `number` porque este servicio no suma saldos.

---



# API


| Método | Path            | Descripción                                                 |
| ------ | --------------- | ----------------------------------------------------------- |
| POST   | `/transactions` | Ejecuta una transacción (header opcional `Idempotency-Key`) |
| GET    | `/transactions` | Filtros `accountId` / `status` / `type` + paginación cursor |


---



## POST `/transactions`

Ejecuta una transacción contra el proveedor externo.

### Request

```http
POST /transactions
Content-Type: application/json
Idempotency-Key: optional-key-123
```

```json
{
  "accountId": "acc-123456",
  "type": "CREDIT",
  "amount": 1500.0,
  "currency": "MXN",
  "description": "Transferencia recibida"
}
```



### Business rejection

Un rechazo de negocio del proveedor se persiste como `REJECTED`.

`failureReason` contiene únicamente el `message` del proveedor; el `code` no se expone en ese campo.

### HTTP status codes


| Status | Caso                                                                    |
| ------ | ----------------------------------------------------------------------- |
| `201`  | Transacción ejecutada o rechazada por negocio                           |
| `400`  | Request inválido o regla de negocio incumplida                          |
| `409`  | Misma `Idempotency-Key` utilizada con otro body                         |
| `502`  | El proveedor respondió un `4xx` que no representa un rechazo de negocio |
| `503`  | Timeout, error de red, `5xx` o circuit breaker abierto                  |


---



# Idempotency

El endpoint soporta el header opcional (en produccion debe ser obligatoria):

```http
Idempotency-Key: <5-36 characters>
```

La idempotencia se aplica únicamente cuando el header está presente.

---



# GET `/transactions`

Consulta las transacciones almacenadas.

### Request

```http
GET /transactions?accountId=acc-123456&status=EXECUTED&type=CREDIT&limit=10&cursor=<cursor>
```

Filtros y paginación, todos opcionales: `accountId`, `status`, `type`, `limit`, `cursor`.

### Pagination

Cursor-based sobre `(created_at, id)`.


| Parámetro | Default | Máximo |
| --------- | ------- | ------ |
| `limit`   | 10      | 100    |




### Response

```json
{
  "data": [
    {
      "id": "transaction-123",
      "accountId": "acc-123456",
      "type": "CREDIT",
      "amount": 1500.0,
      "currency": "MXN",
      "status": "EXECUTED"
    }
  ],
  "nextCursor": "eyJjcmVhdGVkQXQiOi..."
}
```

`nextCursor` es `null` cuando no hay más resultados. Un cursor inválido responde `400`.

### Porque cursor pagination?

El enunciado menciona `page` / `limit`. Acá se usa cursor porque `OFFSET` se degrada con millones de filas: la base recorre cada vez más registros para llegar a la página pedida.

El keyset usa el índice `(created_at, id)` y continúa desde la última posición conocida.

No se expone `total`: un `COUNT(*)` recorrería el filtro entero en cada request.

---



# Provider Mock

`mock-provider/` es una app Nest mínima, **aparte** del servicio entregable.

Saldo inicial simulado:

```text
$10,000 MXN
```


| Operation         | Result                          |
| ----------------- | ------------------------------- |
| `CREDIT`          | `APPROVED`                      |
| `DEBIT <= 10,000` | `APPROVED`                      |
| `DEBIT > 10,000`  | `REJECTED / INSUFFICIENT_FUNDS` |


En el último caso la API no llega al proveedor: el dominio ya responde `400`.

Los `REJECTED` de negocio del proveedor se cubren en unitarios con el puerto mockeado.

---



# Testing

```bash
npm test #pruebas unitarias
npm run test:e2e #pruebas end to end
```

---



# Uso de la IA

Se usó **Cursor** para:

- boilerplate inicial (Nest hexagonal, Docker, mock)
- tests unitarios
- elaboración de este README

Fuera del alcance del challenge, un skill de Cursor orquesta y ejecuta los tests del proyecto (unitarios y e2e). Eso **no** forma parte de la entrega.

Las decisiones las tomé yo frente al código:

La IA fue herramienta de productividad, no sustituto de las decisiones de diseño.