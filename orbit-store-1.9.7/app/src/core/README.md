# Native Core Utilities

## Overview

This package provides native controller input, UI timing and animation, settings serialization, save-file storage, and version lookup.

## Interface

- `InputTracker` folds raw controller samples into logical action edges, held actions, navigation, and normalized analog controls. `HeldStep` emits signed steps from paired actions. [input.hpp:InputTracker] [held_step.hpp:HeldStep]
- `FrameStats` records frame time, and the tween helpers provide interpolation, easing, spring motion, and timers. [frame_stats.hpp:FrameStats] [tween.hpp:Spring] [tween.hpp:Timer]
- The byte reader and writer handle little-endian fields. Save helpers wrap typed, versioned payloads and read or write files. Settings use this payload format. The version helper reads the formatted `contentVersion` from a package manifest. [bytes.hpp:Reader] [bytes.hpp:Writer] [save_file.hpp:encode] [save_file.hpp:decode] [settings.hpp:Settings] [version.hpp:read_content_version]

## Invariants

- Input tracking accumulates edges across samples to retain short taps. Disconnection or interception releases held actions. [input.cpp:InputTracker::update]
- Save decoding requires the expected kind, exact size, magic, and checksum. Settings decoding requires version 1 and full payload consumption. A failed decode leaves the settings output untouched. [save_file.cpp:decode] [settings.cpp:decode_settings]
- File reads enforce the byte limit and change the destination string only on success. [save_file.cpp:read_file]

## Side Effects

- `write_atomic` writes and syncs a sibling temporary file before renaming it. If the first rename fails, it can remove the existing destination before retrying. [save_file.cpp:write_atomic]
- File helpers read bounded files, list names via an index or directory enumeration, and create or validate a directory. [save_file.cpp:read_file] [save_file.cpp:list_files] [save_file.cpp:ensure_directory]

## Verification

Run `make test` from `app/` in the native build container.
