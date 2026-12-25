# Orbit Service

## Overview

The C service serves the browser application and the HTTP API used by the browser and native TV app. It owns catalogue data, pairing, queued transfers, storage operations, and persistent console state. [main.c:main] [api.c:route] [orbit.h:Orbit]

## Interface

- The service exposes system capabilities, catalogue and add-on feeds, source settings, and pairing bootstrap. Paired API routes manage downloads, storage, files, library, updates, diagnostics, accounts, and receiver transfers. [api.c:route]
- Catalogue responses use reference-counted views with gzip negotiation. The console-local session route provides data needed to connect the native client. [catalog_view.h:catalog_view_get] [catalog_view.h:catalog_body_release] [api.c:route]
- The desktop service accepts a state directory, storage root, HTTP port, listener mode, system root, and runtime image. [main.c:main]
- The download queue accepts curated releases and validated direct links. The receiver exposes owner-scoped transfer progress, chunk submission, and folder publication. [queue.c:job_create_delivery_locked] [queue.c:job_create_link_locked] [receive.c:receive_status] [receive.c:receive_chunk] [receive.c:receive_bundle]
- Files dispatches storage operations, and the library adapts inventory and actions from supported mount providers. Service and TV app updates expose separate status and installation actions. [files.c:files_action] [library.c:library_snapshot] [library.c:library_action] [updates.c:updates_action] [tvapp.c:tvapp_action]

## Invariants

- Startup acquires a single-instance state lock and loads persisted state before starting the API. Shutdown keeps the API available while workers reach their durable checkpoints. [main.c:main]
- API requests validate the local Host and any supplied Origin. Paired routes require the current bearer token. [api.c:route] [api.c:authorized]
- State snapshots are taken under the shared mutex and saved after unlocking. State file updates are ordered by generation. Operations that reserve storage account for remaining bytes and overlapping paths. [orbit.h:state_snapshot_locked] [orbit.h:state_snapshot_save] [state_file.h:state_file_write] [orbit.h:StorageHold] [orbit.h:storage_hold_conflict_locked]
- Downloads and the Files view share extraction serialization. The transfer writer owns durable checkpoints, while the caller owns its file descriptor and job. [extract.h:extraction_mutex] [transfer_writer.h:transfer_writer_start] [transfer_writer.h:transfer_writer_drain]
- Transfers publish only after validating expected size, durable progress, and any supplied checksum. A completed transfer cannot overwrite an existing destination. Receiver progress becomes durable only after a file flush and journal save. [transfer.c:run_job] [transfer.c:checksum] [receive.c:worker]
- An install requires a recently checked version and checksum. Package receipts save the installing state before platform submission and recover unknown in-flight status as unconfirmed. [updates.c:updates_action] [tvapp.c:tvapp_action] [packages.c:submit] [packages.c:load]

## Side Effects

- State persistence writes and synchronizes a temporary file before replacing `state.json`. Pairing and job/settings changes persist state or wake workers. [state_file.h:state_file_write] [api.c:route]
- Artwork workers request eligible catalogue images, keep bounded memory and disk caches, and release cache resources on shutdown. [art.c:request_art] [art.c:worker] [art.c:art_stop] [art_disk.c:art_disk_save]
- Startup and updates can save the embedded runtime. Manager-specific copies are refreshed for consented integrations. [main.c:main] [autoboot.c:autoboot_install] [autoboot.c:autoboot_sync]
- File, library, and receiver operations can reserve storage and publish, move, or remove approved items. Applicable completions can trigger package processing, library scans, or automatic shutdown scheduling. [files.c:run] [library.c:verified_move] [receive.c:bundle_commit] [packages.c:packages_completed] [power.c:power_tick]

## Verification

Run `make test-backend` from a full source checkout with the host build prerequisites. The release source bundle omits the service development tests. See the [build guide](../BUILDING.md) for container commands and focused checks.
