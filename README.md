# Clean Architecture in TypeScript: Parking Lot

![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=nodedotjs&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pg--promise-4169E1?logo=postgresql&logoColor=white) ![Jest](https://img.shields.io/badge/Jest-29-C21325?logo=jest&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A study project that applies Clean Architecture to a small parking lot domain. The same use case is exposed through two interchangeable HTTP frameworks (Express and Hapi) and backed by two interchangeable repositories (Postgres and in-memory), showing how business rules stay independent from frameworks and databases.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [License](#license)

## Features

- `ParkingLot` and `ParkedCar` entities with business rules: opening hours, capacity check and plate format validation (`AAA-9999`).
- `EnterParkingLot` use case: rejects cars when the lot is closed or full, otherwise records the parked car.
- `GetParkingLot` use case exposed as `GET /parkingLots/:code`, returning the lot with its current number of occupied spaces.
- Same controller served by Express or Hapi through small framework adapters.
- `ParkingLotRepository` port with a Postgres implementation (pg-promise) and an in-memory implementation.

`LeaveParkingLot`, listed in `model.txt`, is not implemented yet.

## Tech Stack

- TypeScript (compiled with `tsc` to CommonJS in `dist/`)
- Node.js
- Express 4 and Hapi 21
- PostgreSQL via pg-promise
- Jest 29 (runs against the compiled JavaScript)

## Architecture

```mermaid
flowchart LR
    HTTP[Express / Hapi] --> AD[Framework adapters] --> CT[ParkingLotController]
    CT --> UC[Use cases]
    UC --> PORT[[ParkingLotRepository]]
    UC --> ENT[Entities]
    SQL[SQL repository] -. implements .-> PORT
    MEM[Memory repository] -. implements .-> PORT
    SQL --> PG[(PostgreSQL)]
```

`src/core` (entities, use cases, repository interface) has no dependency on the outer layers. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the layers, request flow and persistence details.

## Getting Started

### Prerequisites

- Node.js 18+ and npm
- TypeScript compiler available as `tsc` on the PATH (the npm scripts call `tsc`, but `typescript` is not listed in `package.json`), e.g. `npm install -g typescript`
- PostgreSQL 12+ (or Docker)

### Installation / Configuration

```bash
npm install
```

There are no environment variables. The database connection is hard-coded in `src/infra/database/Database.ts`:

| Setting | Value |
|---|---|
| Host / port | `localhost:5432` |
| Database | `cleanarchts` |
| User / password | `nuxeo` / `nuxeo` |

Start a matching Postgres with Docker:

```bash
docker run -d --name cleanarchts-db -p 5432:5432 \
  -e POSTGRES_USER=nuxeo -e POSTGRES_PASSWORD=nuxeo -e POSTGRES_DB=cleanarchts \
  postgres:16
```

No migration is committed. The following schema is inferred from the queries in `ParkingLotSQLRepository` and is enough to run the app and the test:

```sql
create table parkinglot (
  code       text primary key,
  capacity   integer not null,
  open_hour  integer not null,
  close_hour integer not null
);

create table parkedcar (
  code  text not null references parkinglot (code),
  plate text not null,
  date  timestamp not null
);

insert into parkinglot (code, capacity, open_hour, close_hour) values ('shopping', 5, 8, 22);
```

### Running

```bash
npm run express   # compile and start the Express server on port 3000
npm run hapi      # compile and start the Hapi server on localhost:3000
```

Both servers expose the same route. Run only one at a time, since both use port 3000.

Note: `npm run main` points to `dist/main.js`, but `tsc` emits `dist/src/main.js` (the `test/` folder is compiled too), so that script currently fails. `src/main.ts` only prints `main`.

### Running tests

```bash
npm test   # tsc && jest ./dist --coverage --verbose
```

The only active test (`Should enter parking lot`) uses `ParkingLotSQLRepository`, so it needs the Postgres database above with the `shopping` lot and an empty `parkedcar` table. The test inserts a car, so clear `parkedcar` before running it again. The in-memory tests (`Should get parking lot`, `Should be closed`, `Should be full`) are marked `test.skip`. Coverage is written to `coverage/` (git-ignored).

## Usage

| Method | Path | Description |
|---|---|---|
| `GET` | `/parkingLots/:code` | Returns the parking lot and its occupied spaces |

```bash
curl http://localhost:3000/parkingLots/shopping
```

```json
{"code":"shopping","capacity":5,"openHour":8,"closeHour":22,"occupiedSpaces":0}
```

## Project Structure

```
.
├── docs/ARCHITECTURE.md          # layers, diagrams and data flow
├── model.txt                     # initial domain sketch (entities and use cases)
├── src/
│   ├── core/
│   │   ├── entity/               # ParkingLot, ParkedCar
│   │   ├── repository/           # ParkingLotRepository interface (port)
│   │   └── usecase/              # EnterParkingLot, GetParkingLot
│   ├── controller/               # ParkingLotController
│   ├── adapter/                  # Express/Hapi handler adapters, ParkingLot factory
│   ├── infra/
│   │   ├── database/             # pg-promise connection
│   │   ├── http/                 # express.ts and hapi.ts servers
│   │   └── repository/           # SQL and in-memory repositories
│   └── main.ts                   # placeholder entry point
└── test/EnterParkingLot.test.ts  # Jest tests
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
