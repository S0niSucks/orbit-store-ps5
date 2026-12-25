# Native Application Source

## Overview

The PS5 entry point connects the display, controller, audio, storefront, service client, and renderer before entering the frame loop. [main.cpp:main]

## Interface

- The storefront client and artwork cache use separate transports to the loopback service on port 34177. The application can open the local browser storefront and hand off a selected game to the browser. [main.cpp:kBackend] [main.cpp:kPort] [main.cpp:kBrowserUrl] [main.cpp:main]
- [Audio](./audio/README.md) mixes cue playback and music. [Core](./core/README.md) supplies input and state utilities. [Graphics](./gfx/README.md) handles native drawing and text. [Platform](./platform/README.md) connects to console services. [Runtime](./runtime/README.md) supplies the allocation and startup shims. [UI primitives](./ui/README.md) provide themes, widget drawing, and feedback.
- [Native storefront](./orbit/README.md) supplies service state, catalogue models, appearance, and artwork.

## Invariants

- The store ticks every frame. While the provider dialog is visible, including its closing frame, the storefront receives no controller input. [main.cpp:main]
- The saved language preference takes precedence over the mapped console language. Language revision changes refresh direction and font fallback. [main.cpp:main]

## Side Effects

- Startup reads packaged fonts, sound effects, translations, and saved preferences. It creates renderer textures, starts the store and artwork clients, and enables audio output. [main.cpp:kAssets] [main.cpp:load_font] [main.cpp:main]
- The frame loop updates the display and controller feedback. The app requests splash dismissal after the first successful buffer swap. [main.cpp:main]

## Verification

Run `make test` from `app/` in the native build container. Check the native display, controller, provider dialog, and startup on PS5.
