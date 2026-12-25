# Native Storefront

## Overview

This package implements the native storefront, appearance choices, service client, catalogue models, and artwork cache.

## Interface

- The typed `Client` uses an injectable HTTP transport. `Store` maintains the service-backed storefront state. [api.hpp:Client] [http.hpp:Transport] [store.cpp:Store] [store.cpp:tick]
- Model helpers parse service data and group and filter catalogue entries, select release options, and plan available storage. [model.hpp:parse_catalog] [model.hpp:group_games] [model.hpp:browse] [model.hpp:preferred_release] [model.hpp:plan_space]
- `ArtCache` provides texture lookup and worker-side loading. `NativeProvider` manages the lifecycle of an optional platform provider window. [art.hpp:ArtCache] [native_provider.hpp:NativeProvider]
- `App` routes controller input and navigation, then draws the active screen and overlays. Screens return navigation as an `Intent`. [app.cpp:App::update] [app.cpp:App::handle_intent] [app.cpp:App::draw] [screens.hpp:Intent]
- Library looks up details by title ID and source key, with a title ID fallback. The game page plans game and add-on bundles across all four appearances. [library.cpp:LibraryScreen::show_game] [game_everything.cpp:GamePage::ev_plan]

## Invariants

- Blocking service calls belong on workers. Each socket request uses one connection, and responses have a bounded size. [api.hpp:Client] [http.hpp:SocketTransport] [http.hpp:kDefaultLimit]
- Downloads reserve a 16 MiB margin in the space calculation. Catalogue filters require one release to satisfy the selected conditions together. [model.hpp:kSpaceMargin] [model.hpp:plan_space] [model.hpp:browse]
- Artwork decoding preserves proportions without upscaling. Texture uploads and eviction occur on the frame thread. [image.hpp:decode] [art.hpp:ArtCache::tick]
- The transport and optional starter outlive `Store`. Its worker handles commands in order, and the frame thread applies results through `tick` without waiting on network requests. [store.hpp:Store] [store.hpp:Store::tick] [thread.hpp:Inbox]
- Catalogue polling advances its revision key after fetching the catalogue and either fetching add-ons or determining that the service lacks add-on support. Translation loading falls back to English and keeps earlier catalogues alive for outstanding string references. [store.cpp:Store::poll_once] [i18n.cpp:load]
- Source setup can block catalogue views while Library and Downloads remain available once the app is ready. Active modals receive input before their underlying screens. [app.cpp:App::content_blocked] [app.cpp:App::update_sections]
- Files uses snapshots matching the active storage ID and path. Deleting files from download history requires a preview that permits deletion. Installing an add-on from Downloads requires a separate confirmation. [files.cpp:LibraryScreen::file_entries] [downloads.cpp:DownloadsScreen::update_clear] [downloads.cpp:DownloadsScreen::update_installation]
- Explicit download destinations stay unresolved when disconnected. During an appearance preview, preference saves retain the last confirmed appearance. [game_page.cpp:GamePage::drive] [look.cpp:choose] [look.cpp:save]

## Side Effects

- The client can change service settings and issue download, storage, and package operations. Appearance preferences can be saved locally. [api.hpp:Client] [look.hpp:kPrefsPath] [look.hpp:load]
- Artwork lookup can queue work and frame updates can create or release textures. Provider dialog sessions can open, report status, and close a platform window. [art.hpp:ArtCache::get] [art.hpp:ArtCache::tick] [native_provider.hpp:ProviderWindow] [native_provider.hpp:NativeProvider::tick]
- Downloads requests faster polling while its screen or forms are active. Files refreshes listings after file mutations or completed operations. [downloads.cpp:DownloadsScreen::update] [files.cpp:LibraryScreen::update_files]

## Verification

Run `make test` and `make preview` from `app/` in the native build container.
