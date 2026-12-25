# Orbit Store 1.9.7 source

## Overview

This source bundle builds the React browser interface, the PS5 service and launcher, and the native TV app. See [build and packaging instructions](./BUILDING.md).

## Interface

- `npm run dev` starts Vite on `127.0.0.1:5177` with a strict port. It forwards `/api` to the service at `127.0.0.1:34177`. [package.json:scripts.dev] [vite.config.ts:server] [config/network.json:httpPort]
- `npm run typecheck` runs TypeScript's build-mode check. `npm run build` checks the catalogue, builds the TypeScript and browser bundle, then embeds the result. [package.json:scripts.typecheck] [package.json:scripts.build]
- The service Docker image runs Make from `/work`; its default target is `host`. [Dockerfile:WORKDIR] [Dockerfile:ENTRYPOINT] [Dockerfile:CMD]

## Invariants

- The browser development proxy uses the HTTP port from the shared network configuration. It rewrites the incoming Origin only when it exactly matches the development request host. [vite.config.ts:backend] [vite.config.ts:server.proxy.configure] [config/network.json:httpPort]
- The build stops before embedding if catalogue checks, TypeScript compilation, or Vite fail. The embedding step requires the POSIX project virtual environment. [package.json:scripts.build]

## Side Effects

- The development proxy forwards local API requests to the service and sets the outbound Origin for matching requests. [vite.config.ts:server.proxy]
- The build writes the browser bundle and payload assets. The explicit formatter command rewrites its input files. [package.json:scripts.build] [package.json:scripts.format]

## Verification

Run `npm test` from a full source checkout with the browser tests. The release source bundle omits those tests. See [build and packaging instructions](./BUILDING.md) for component-specific checks.

## Subdirectories and boundaries

- [Launcher](./launcher/README.md) registers the home-screen icon and embeds the runtime.
- [Native TV app](./app/README.md) packages the payload and connects to the service through the [native application entry point](./app/src/README.md).
- [Service](./backend/README.md) owns HTTP, console state, transfer jobs, and storage operations.
- [Browser interface](./src/README.md) renders the catalogue and manages service actions.
- [Build and release tools](./tools/README.md) prepare inputs, compile catalogue data, embed assets, and stage distribution artifacts.
