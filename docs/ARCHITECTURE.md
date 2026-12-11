# Architecture

This project is a small parking lot domain organized according to Clean Architecture. The goal is to keep business rules independent from the web framework and from the database, so that the same use cases can be served by Express or Hapi and persisted in Postgres or in memory.

## Domain model

The domain was sketched in `model.txt`:

- **ParkingLot**: `code`, `capacity`, `openHour`, `closeHour` (plus `occupiedSpaces`, computed from the parked cars).
  - `isOpen(date)`: true when the hour of `date` is between `openHour` and `closeHour` (inclusive).
  - `isFull()`: true when `occupiedSpaces` equals `capacity`.
- **ParkedCar**: `code` (parking lot code), `plate`, `date`. The constructor rejects plates that do not match `AAA-9999`.

Use cases listed in the model: `EnterParkingLot` (implemented) and `LeaveParkingLot` (not implemented yet). `GetParkingLot` was added as a query use case.

## Layers

| Layer | Folder | Responsibility | Depends on |
|---|---|---|---|
| Entities | `src/core/entity` | Business objects and invariants (`ParkingLot`, `ParkedCar`) | nothing |
| Use cases | `src/core/usecase` | Application rules (`EnterParkingLot`, `GetParkingLot`) | entities, repository interface |
| Repository port | `src/core/repository` | `ParkingLotRepository` interface (`getParkingLot`, `saveParkedCar`) | entities |
| Interface adapters | `src/controller`, `src/adapter` | `ParkingLotController` wires a use case to a repository; `ExpressAdapter` / `HapiAdapter` turn a `(params, body)` function into a framework handler; `ParkingLotAdapter` builds a `ParkingLot` from raw data | use cases |
| Frameworks and drivers | `src/infra` | HTTP servers (`http/express.ts`, `http/hapi.ts`), Postgres connection (`database/Database.ts`), repository implementations (`ParkingLotSQLRepository`, `ParkingLotMemoryRepository`) | everything above |

Dependencies point inwards: `core` imports nothing from `adapter`, `controller` or `infra`. The repository interface lives in `core`, and `infra` provides the implementations.

```mermaid
flowchart TB
    subgraph infra["Frameworks & drivers (src/infra)"]
        EX[http/express.ts]
        HA[http/hapi.ts]
        SQL[ParkingLotSQLRepository]
        MEM[ParkingLotMemoryRepository]
        DB[(Postgres via pg-promise)]
    end
    subgraph adapters["Interface adapters"]
        EXA[ExpressAdapter]
        HAA[HapiAdapter]
        CTRL[ParkingLotController]
        PLA[ParkingLotAdapter]
    end
    subgraph core["Core (src/core)"]
        UC1[GetParkingLot]
        UC2[EnterParkingLot]
        REPO[[ParkingLotRepository interface]]
        ENT[ParkingLot / ParkedCar]
    end

    EX --> EXA --> CTRL
    HA --> HAA --> CTRL
    CTRL --> UC1
    UC1 --> REPO
    UC2 --> REPO
    UC2 --> ENT
    SQL -. implements .-> REPO
    MEM -. implements .-> REPO
    SQL --> PLA
    MEM --> PLA
    PLA --> ENT
    SQL --> DB
```

## Request flow: `GET /parkingLots/:code`

```mermaid
sequenceDiagram
    participant C as Client
    participant H as Express or Hapi
    participant A as ExpressAdapter / HapiAdapter
    participant PC as ParkingLotController
    participant UC as GetParkingLot
    participant R as ParkingLotSQLRepository
    participant PG as Postgres

    C->>H: GET /parkingLots/shopping
    H->>A: req
    A->>PC: getParkingLot(params, body)
    PC->>UC: execute("shopping")
    UC->>R: getParkingLot("shopping")
    R->>PG: select parking lot + count(parked cars)
    PG-->>R: row
    R-->>UC: ParkingLot (via ParkingLotAdapter)
    UC-->>PC: ParkingLot
    PC-->>A: ParkingLot
    A-->>C: JSON
```

## Entering a parking lot

`EnterParkingLot.execute(code, plate, date)`:

1. Loads the `ParkingLot` from the repository (with the current number of occupied spaces).
2. Creates a `ParkedCar` (validates the plate).
3. Throws `The parking lot is closed` if `isOpen(date)` is false.
4. Throws `The parking lot is full` if `isFull()` is true.
5. Persists the parked car with `saveParkedCar`.

This use case is currently exercised only by the tests; it is not exposed over HTTP.

## Persistence

`ParkingLotSQLRepository` uses two tables (inferred from its queries; no migration is committed):

- `parkinglot(code, capacity, open_hour, close_hour)`
- `parkedcar(code, plate, date)`

The occupied spaces of a lot are computed with `count(*)` over `parkedcar` rows that share the lot `code`. `ParkingLotMemoryRepository` keeps a single `shopping` lot (capacity 5, 8h to 22h) and an in-memory array of parked cars, and is meant for tests.

The connection settings are hard-coded in `src/infra/database/Database.ts` (localhost:5432, database `cleanarchts`).
