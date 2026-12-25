# First-run home-screen icon

## Overview

`orbit_store.elf` includes this installer. On its first successful run it adds the `ORBT00001` icon, which opens the running server. The icon depends on the server already running. Payload managers can start the saved runtime, and `orbit_core.elf` provides a server-only build. [runtime_image.c:orbit_runtime_image] [../Makefile:payload-core]

## Interface

- `orbit_launcher_ensure` uses `/user/app`. Its injectable form, `orbit_launcher_ensure_at`, returns 1 after installation, repair, or update, 0 after verifying the current installation, and -1 on failure. [platform_ps5.c:orbit_launcher_ensure] [install.c:orbit_launcher_ensure_at]
- `GET /api/v1/system` reports `launcherStatus`, `launcherError`, and `launcherRegistrationMethod` (`title-directory`, `unavailable`, or `not-needed`). The error records the failing step and system or native error code. [../backend/api.c:launcherRegistrationMethod] [install.c:orbit_launcher_record_error] [platform_ps5.c:orbit_launcher_registration_method]
- The build generates the launcher manifest URL and the server port constant from `config/network.json`. The manifest uses `deeplinkUri`. [../Makefile:build/generated/launcher.h] [../tools/embed-launcher.py:deeplinkUri]

## Invariants

- An existing title requires an exact ownership record. Directory and file checks reject symlinks. An initial partial write is preserved for diagnosis, and complete matching files can be reused on a registration retry. [install.c:orbit_launcher_ensure_at] [install.c:open_dir] [install.c:matches] [install.c:ensure_file]
- The current build's registered files must match byte for byte. A missing or changed build fingerprint triggers an update of differing owned files and re-registration, then records the new fingerprint. [install.c:orbit_launcher_ensure_at] [install.c:fingerprint]
- Registration targets only `ORBT00001`. If title-specific registration is unavailable, setup reports `title-registration-unavailable` before creating or updating launcher files. The server remains available. [platform_ps5.c:prepare] [platform_ps5.c:register_title] [install.c:orbit_launcher_ensure_at]

## Side Effects

- Setup writes `param.json` and `icon0.png` to `/user/app/ORBT00001/sce_sys` and maintains `launcher-owned-v1`, `launcher-ready-v1`, and `launcher-files-v1` in the state directory (normally `/data/orbit-store`). Deleting the title directory causes the installer to clear and sync the old ready record before reinstalling. [platform_ps5.c:orbit_launcher_ensure] [install.c:orbit_launcher_ensure_at] [../backend/main.c:orbit_launcher_ensure]
- Setup releases initialized platform installer resources on exit, including after a filesystem failure. [platform_ps5.c:orbit_launcher_ensure]
- The bootstrap build embeds `build/orbit_runtime.elf`, which the backend saves as `/data/orbit-store/orbit_store.elf`. [runtime_image.c:orbit_runtime_image] [../backend/main.c:autoboot_sync] [../backend/autoboot.c:SAVED]

## Verification

Run `make test-launcher` from a full source checkout with the host build prerequisites. The release bundle omits these development tests. Local tests cover setup, repeat runs, registration retry, ownership conflicts, symlinks, damaged metadata, and native API cleanup. The old registration fallback was exercised on a PS5 on 2026-10-03. Title-only registration and the reboot and auto-start lifecycle require separate console verification.
