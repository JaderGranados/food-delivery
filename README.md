# Food Delivery

Backend for a food-delivery platform, built as a single NestJS application. It is organized as hexagonal architecture in vertical slices, one per bounded context: ordering, catalog, delivery, payments, promotions, ratings and customers. Each context keeps its own domain, application and infrastructure layers, and import boundaries are enforced by an architecture lint step. Persistence is in-memory for now, and request validation uses class-validator DTOs with a global `ValidationPipe`.

**Stack:** NestJS 12, TypeScript (strict, ESM), Yarn 1, Vitest, oxlint, Prettier, dependency-cruiser.

## Getting started

```bash
yarn install
yarn start:dev        # run the API in watch mode
yarn build
yarn start:prod       # run the built app
```

## Quality checks

```bash
yarn lint             # oxlint + architecture rules
yarn typecheck        # tsc --noEmit
yarn test             # unit tests
yarn test:e2e         # end-to-end tests
yarn format:check     # prettier
```

## Project layout

```
src/modules/<context>/{domain,application,infrastructure}
src/shared/{domain,application,infrastructure}   # shared kernel
```

Ports live in `application/ports/` and are bound to adapters in each context's Nest module. See `AGENTS.md` for the detailed conventions.

## Resources

- [NestJS Documentation](https://docs.nestjs.com)

## License

UNLICENSED (private project).
