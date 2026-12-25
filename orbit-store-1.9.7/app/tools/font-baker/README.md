# Font Atlas Baker

## Overview

The host build uses this program to produce the native renderer's `.huifont` assets. [bake_font.cpp:main]

## Interface

- The command takes an input font and output path, then optional pixel size, SDF range, atlas cap, and glyph selector (`basic`, `european`, or `file:<list>`). [bake_font.cpp:main] [bake_font.cpp:codepoints]

## Invariants

- The baker reads face zero and rejects CFF outlines. It keeps glyph metrics when there is no bitmap. Output stores the format header, code-point-sorted glyphs, sorted kerning pairs, and single-channel atlas pixels. [bake_font.cpp:main] [bake_font.cpp:put]

## Side Effects

- Reads the font and optional code-point list. Replaces the output file, reports missing glyphs and errors on stderr, and prints atlas statistics on success. [bake_font.cpp:main]

## Verification

Run `make test` from `app/` in the native build container. See the [build guide](../../../BUILDING.md) for the font rebuilding workflow.
