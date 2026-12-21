<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-en-dark.svg">
  <img src="docs/assets/banner-en-light.svg" alt="Arturia, personal assistant" width="100%">
</picture>

[![Validate](https://github.com/matigaleanodev/arturia/actions/workflows/ci.yml/badge.svg?branch=dev)](https://github.com/matigaleanodev/arturia/actions/workflows/ci.yml)
[![Angular 22](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)](https://angular.dev/overview)
[![Node.js 24](https://img.shields.io/badge/Node.js-24-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/en/download)
[![TypeScript 6.0](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/docs/)
[![MPL-2.0](https://img.shields.io/badge/license-MPL--2.0-blue)](LICENSE)

[Español](README.es.md)

Arturia is an open-source, self-hosted personal assistant you can use as a base for your own. This repository contains the Angular web client: you sign in, pick a scope and chat with replies that stream in as they are written. Its interface is in Spanish.

## What it does

- **Personal and Work scopes:** each scope keeps its own conversation history, and the browser reopens the last one you used.
- **Streamed replies:** text arrives over Server-Sent Events, resumes after a dropped connection, falls back to a snapshot and can be stopped at any time.
- **Safe Markdown:** replies render a Markdown subset from a parsed tree, never as raw HTML.
- **Sign-in with Amazon Cognito:** hosted UI with the authorization code flow and PKCE, plus a verification code.
- **Saber and Saber Alter:** light and dark themes, or follow the device.
- **Desktop and mobile:** collapsible sidebar on wide screens and a drawer on small ones.
- **One build for every deployment:** each deployment publishes its own `/config.json`.
- **Fixture mode:** a synthetic conversation that runs without a backend.

## How it fits together

```mermaid
flowchart LR
  browser["Arturia web client<br/>(this repository)"]
  hosting["S3 + CloudFront<br/>static hosting"]
  cognito["Amazon Cognito<br/>hosted UI"]
  api["Arturia API<br/>REST + SSE"]
  hosting -- "serves the build and /config.json" --> browser
  browser -- "sign-in with PKCE" --> cognito
  browser -- "conversations and turns" --> api
```

The client talks only to Arturia API and to the Cognito hosted UI. The hosting, the API and the user pool are defined in [Arturia API](https://github.com/matigaleanodev/arturia-api). See [Architecture](docs/architecture.md) for the structure and design decisions.

## Tech stack

Angular 22 (standalone components, signals, router), TypeScript 6 in strict mode, Tailwind CSS 4, Vitest, Playwright with axe-core, and TypeScript types generated from the OpenAPI and SSE schemas.

## Getting started

Use the Node.js version in [`.nvmrc`](.nvmrc) and npm 11.19.1. Start a local session with synthetic data.

```sh
nvm use
npm ci
npm run start:fixtures
```

Open `http://localhost:4200`. The fixture session runs without an API or a Cognito account.

To connect to your own API, serve the app over HTTPS and publish `/config.json` as described in [Configuration](docs/configuration.md). Run the checks in [Testing](docs/testing.md) before opening a pull request.

## Documentation

- [Architecture](docs/architecture.md)
- [Configuration](docs/configuration.md)
- [API contract](docs/api-contract.md)
- [Testing](docs/testing.md)

## Companion repository

- [Arturia API](https://github.com/matigaleanodev/arturia-api): serverless API and AWS infrastructure.

## Author and license

Maintained by [Matías Galeano](https://github.com/matigaleanodev). Licensed under the [Mozilla Public License 2.0 (MPL-2.0)](LICENSE). See [NOTICE](NOTICE) for copyright and attribution.
