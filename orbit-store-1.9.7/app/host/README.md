# Native Host Preview

## Overview

The Linux host preview uses the production app and renderer with an in-process service fixture or an explicitly selected compatible service. [preview_main.cpp:main] [fixture.hpp:Fixture]

## Interface

- `make preview` builds and runs the host executable. The executable takes asset and output directories, an optional scenario or `all`, and optional width and height. It defaults to 1920 by 1080. [../Makefile:preview] [preview_main.cpp:main]
- `Fixture` implements the transport interface for simulated catalogue, download, storage, library, and settings requests. Preview scenarios can exercise onboarding, offline mode, provider settings, updates, and full drives. [fixture.hpp:Fixture] [fixture.hpp:FixtureMode] [fixture.cpp:Fixture::send] [preview_main.cpp:scenarios]

## Invariants

- Fixture runs use invented data and separate instances for the store and artwork transport. With `ORBIT_BACKEND` set, the runner selects scenarios marked eligible for a live service. [fixture.hpp:Fixture] [preview_main.cpp:main] [preview_main.cpp:scenarios]
- The preview renders through surfaceless EGL. Missing required fonts, context initialization, or framebuffer setup aborts the run. [preview_main.cpp:open_context] [preview_main.cpp:load_font] [preview_main.cpp:main]

## Side Effects

- Captures write PNG files into the selected output directory. The host platform logs to stderr. [preview_main.cpp:main] [platform_host.cpp:hui::sys::log]
- Fixture mutations stay in memory. Live scenarios can send service requests that change catalogue, setup, or favourite state. [fixture.cpp:Fixture::send] [preview_main.cpp:scenarios] [preview_main.cpp:main]

## Verification

Run `make preview` from `app/` in the native build container and inspect the generated PNGs.
