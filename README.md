# Shared runtime

Shared infrastructure utilities used by the Gateway and backend services; it is a library, not a separately deployed microservice.

## Responsibilities

- Provides database transactions, messaging utilities and HTTP/runtime helpers.
- Contains no shared business entities or cross-service ORM model.

## Technology

TypeScript, NestJS, PostgreSQL, RabbitMQ.

## C4 architecture

The diagram is a C4 **container view** focused on this repository and its relevant neighbors. It is generated from [Structurizr DSL](docs/architecture/workspace.dsl) using default styles, without custom colors. Arrows show the direction of an interaction; the full model also records message flows.

![C4 container view: Shared runtime](docs/architecture/containers.svg)

This view shows example consuming containers. The package is linked into those applications at build time, so it is deliberately **not** represented as a deployable container.

To inspect or regenerate the diagram, open `docs/architecture/workspace.dsl` in Structurizr. With the Structurizr CLI and Graphviz installed:

```sh
structurizr.sh validate -workspace docs/architecture/workspace.dsl
mkdir -p /tmp/parklink-diagram
structurizr.sh export -workspace docs/architecture/workspace.dsl -format dot -output /tmp/parklink-diagram
dot -Tsvg /tmp/parklink-diagram/structurizr-Containers.dot -o docs/architecture/containers.svg
```

## Build in the integrated workspace

```sh
npm ci
npm run build:shared
npm run build -w @parklink/@parklink/runtime
```

## Repository boundary

This repository is a snapshot of `packages/runtime` from [parklink-platform](https://github.com/1ASI0728-2620-16363-ParkLink/parklink-platform). Use the integrated workspace for the root npm configuration, shared dependencies, Docker build context, tests and local infrastructure. The repositories do not automatically synchronize.
