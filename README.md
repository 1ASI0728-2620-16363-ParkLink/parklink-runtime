# Biblioteca de infraestructura compartida

Biblioteca utilizada por la pasarela y los servicios del backend; no es un microservicio ni se despliega de forma independiente.

## Responsabilidades

- Centraliza conexiones, transacciones y migraciones de PostgreSQL.
- Proporciona utilidades HTTP para autenticación, autorización, errores, observabilidad y arranque de servicios.
- Facilita mensajería con RabbitMQ mediante bandejas de salida y entrada, reintentos y colas de mensajes fallidos.
- No contiene entidades de negocio compartidas ni modelos ORM entre servicios.

## Tecnologías

TypeScript, NestJS, PostgreSQL y RabbitMQ.

## Arquitectura C4

El diagrama muestra una **vista de contenedores C4** centrada en este componente y sus relaciones relevantes. Se genera desde [Structurizr DSL](docs/architecture/workspace.dsl) con los estilos predeterminados, sin colores personalizados. Las flechas indican la dirección de cada interacción. El diagrama se conserva en inglés.

![Diagrama C4 de Biblioteca de infraestructura compartida](docs/architecture/containers.svg)

La vista muestra ejemplos de componentes que consumen la biblioteca. Como se integra durante la compilación, no se representa como un contenedor desplegable independiente.

Para consultar o regenerar el diagrama, abra `docs/architecture/workspace.dsl` en Structurizr. Con Structurizr CLI y Graphviz instalados:

```sh
structurizr.sh validate -workspace docs/architecture/workspace.dsl
mkdir -p /tmp/parklink-diagram
structurizr.sh export -workspace docs/architecture/workspace.dsl -format dot -output /tmp/parklink-diagram
dot -Tsvg /tmp/parklink-diagram/structurizr-Containers.dot -o docs/architecture/containers.svg
```

## Compilación en el espacio integrado

```sh
npm ci
npm run build:shared
npm run build -w @parklink/runtime
```

## Relación con el proyecto

Este repositorio es una copia independiente de `packages/runtime` en [parklink-platform](https://github.com/1ASI0728-2620-16363-ParkLink/parklink-platform). Use el espacio integrado para la configuración npm, las dependencias compartidas, el contexto de Docker, las pruebas y la infraestructura local. Los repositorios no se sincronizan automáticamente.
