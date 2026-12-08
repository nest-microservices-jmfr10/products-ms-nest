# AGENTS.md — products-ms

Microservicio de productos (TCP) con Prisma y SQLite.

## Stack

- NestJS 11.2.9
- TypeScript 5.7.3
- RxJS 7.8.1
- Prisma 7.5.0
- Jest 29.7.0

## Comandos

Gestor de paquetes: `npm`.

| Comando | Ejecuta |
|---|---|
| `npm run build` | `nest build` |
| `npm run format` | `prettier --write "src/**/*.ts" "test/**/*.ts"` |
| `npm start` | `nest start` |
| `npm run start:dev` | `nest start --watch` |
| `npm run start:debug` | `nest start --debug --watch` |
| `npm run start:prod` | `node dist/main` |
| `npm run lint` | `eslint "{src,apps,libs,test}/**/*.ts" --fix` |
| `npm test` | `jest` |
| `npm run test:watch` | `jest --watch` |
| `npm run test:cov` | `jest --coverage` |
| `npm run test:debug` | `node --inspect-brk -r tsconfig-paths/register -r ts-node/register node_modules/.bin/jest --runInBand` |
| `npm run test:e2e` | `jest --config ./test/jest-e2e.json` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/products/` | Controller (message patterns), service, DTOs |
| `src/prisma.service.ts` | Cliente Prisma (better-sqlite3) |
| `prisma/` | Esquema y migraciones |

## Arquitectura

- `createMicroservice` TCP; soft delete con campo `available`.

## Convenciones

- Errores como `RpcException`.
- Cambios de modelo con migración Prisma.

## Precauciones

- Base local `dev.db`; `DATABASE_URL` tipo `file:./dev.db`.
- Variables de entorno: `PORT`, `DATABASE_URL`. No versionar valores reales.

Más detalle en [README.md](./README.md).
