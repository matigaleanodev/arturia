<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-es-dark.svg">
  <img src="docs/assets/banner-es-light.svg" alt="Arturia, asistente personal" width="100%">
</picture>

[![Validate](https://github.com/matigaleanodev/arturia/actions/workflows/ci.yml/badge.svg?branch=dev)](https://github.com/matigaleanodev/arturia/actions/workflows/ci.yml)
[![Angular 22](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)](https://angular.dev/overview)
[![Node.js 24](https://img.shields.io/badge/Node.js-24-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/en/download)
[![TypeScript 6.0](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/docs/)
[![MPL-2.0](https://img.shields.io/badge/license-MPL--2.0-blue)](LICENSE)

[English](README.md)

Arturia es un asistente personal autoalojado y de código abierto que podés usar como base para crear el tuyo. Este repositorio contiene el cliente web en Angular: iniciás sesión, elegís un ámbito y conversás con respuestas que llegan a medida que se escriben. La interfaz está en español.

## Qué hace

- **Ámbitos Personal y Laboral:** cada ámbito tiene su propio historial de conversaciones, y el navegador vuelve a abrir el último que usaste.
- **Respuestas en streaming:** el texto llega mediante Server-Sent Events, se reanuda si se corta la conexión, recurre a un snapshot y se puede detener en cualquier momento.
- **Markdown seguro:** las respuestas muestran un subconjunto de Markdown a partir de un árbol, nunca como HTML crudo.
- **Inicio de sesión con Amazon Cognito:** interfaz alojada con el flujo de código de autorización y PKCE, más un código de verificación.
- **Saber y Saber Alter:** temas claro y oscuro, o el del dispositivo.
- **Escritorio y móvil:** barra lateral colapsable en pantallas anchas y menú desplegable en las chicas.
- **Un solo build para cada despliegue:** cada despliegue publica su propio `/config.json`.
- **Modo fixtures:** una conversación sintética que funciona sin backend.

## Cómo se integra

```mermaid
flowchart LR
  browser["Cliente web de Arturia<br/>(este repositorio)"]
  hosting["S3 + CloudFront<br/>hosting estático"]
  cognito["Amazon Cognito<br/>interfaz alojada"]
  api["Arturia API<br/>REST + SSE"]
  hosting -- "sirve el build y /config.json" --> browser
  browser -- "inicio de sesión con PKCE" --> cognito
  browser -- "conversaciones y turnos" --> api
```

El cliente se comunica solo con Arturia API y con la interfaz alojada de Cognito. El hosting, la API y el grupo de usuarios se definen en [Arturia API](https://github.com/matigaleanodev/arturia-api). Consultá [Arquitectura](docs/architecture.es.md) para ver la estructura y las decisiones de diseño.

## Stack tecnológico

Angular 22 (componentes standalone, señales, router), TypeScript 6 en modo estricto, Tailwind CSS 4, Vitest, Playwright con axe-core y tipos TypeScript generados a partir de los esquemas OpenAPI y SSE.

## Primeros pasos

Usá la versión de Node.js indicada en [`.nvmrc`](.nvmrc) y npm 11.19.1. Iniciá una sesión local con datos sintéticos.

```sh
nvm use
npm ci
npm run start:fixtures
```

Abrí `http://localhost:4200`. La sesión de prueba funciona sin una API ni una cuenta de Cognito.

Para conectar tu propia API, serví la aplicación mediante HTTPS y publicá `/config.json` como indica [Configuración](docs/configuration.es.md). Ejecutá las comprobaciones de [Pruebas](docs/testing.es.md) antes de abrir un pull request.

## Documentación

- [Arquitectura](docs/architecture.es.md)
- [Configuración](docs/configuration.es.md)
- [Contrato de API](docs/api-contract.es.md)
- [Pruebas](docs/testing.es.md)

## Repositorio complementario

- [Arturia API](https://github.com/matigaleanodev/arturia-api): API serverless e infraestructura en AWS.

## Autoría y licencia

Mantenido por [Matías Galeano](https://github.com/matigaleanodev). Distribuido bajo la [Mozilla Public License 2.0 (MPL-2.0)](LICENSE). Consultá [NOTICE](NOTICE) para ver el aviso de copyright y las atribuciones.
