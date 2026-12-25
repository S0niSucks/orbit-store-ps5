# PS5 platform adapters

## Overview

The native application uses this package for display, controller input, audio output, provider dialogs, and title lifecycle operations.

## Interface

- `Display` opens the full-screen EGL surface, presents frames, and exposes surface dimensions and errors. [display_egl.hpp:Display]
- `Pad` opens the initial user's controller, reads buffered samples, and exposes light-bar and rumble controls. [pad.hpp:Pad]
- `AudioOut` starts and stops playback from the application-owned mixer. [audio_out.hpp:AudioOut]
- `ProviderDialog` initializes, opens, polls, and closes the native provider window. [provider_dialog.hpp:ProviderDialog]
- The system adapter exposes monotonic time, logging, splash dismissal, sleep, and title exit. [system.hpp:monotonic_us] [system.hpp:log] [system.hpp:hide_splash_screen] [system.hpp:sleep_us] [system.hpp:quit]

## Invariants

- EGL setup requires a positive surface size and OpenGL 4.6 or later. A display-mode change requires reopening EGL and recreating the context's GL objects. [display_egl.cpp:Display::open] [display_egl.hpp:Display]
- A controller read takes at most 64 samples and respects the caller's span capacity. [pad.cpp:Pad::read]
- The mixer outlives the playback thread. `stop` joins the thread before closing the port. [audio_out.cpp:AudioOut::start] [audio_out.cpp:AudioOut::stop]
- The frame thread drives one owned provider dialog at a time. Opening requires initialization and an HTTPS URL. Status polling releases ownership after termination. [provider_dialog.hpp:ProviderDialog] [provider_dialog.cpp:ProviderDialog::open] [provider_dialog.cpp:ProviderDialog::status]

## Side Effects

- Opens and tears down the PS5 EGL context and swaps frames on the native surface. [display_egl.cpp:Display::open] [display_egl.cpp:Display::close] [display_egl.cpp:Display::swap]
- Sends controller light and vibration updates and opens and drains a system audio output port. [pad.cpp:Pad::set_light_bar] [pad.cpp:Pad::rumble] [audio_out.cpp:AudioOut::start] [audio_out.cpp:AudioOut::stop]
- Loads the native browser dialog service and records its lifecycle in the system and provider logs. [provider_dialog.cpp:ProviderDialog::initialize] [provider_dialog.cpp:trace]
- Writes to stdout and the kernel debug log and requests exit through the shell service. [system.cpp:log] [system.cpp:quit]

## Verification

Run `make test` from `app/` in the native build container. Check physical controller controls, display, audio, and the native dialog on PS5.
