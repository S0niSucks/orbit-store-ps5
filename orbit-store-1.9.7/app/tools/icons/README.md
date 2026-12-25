# Native Icon Generator

## Overview

The generator converts the checked-in SVG icon fragments to C++ drawing tables. [generate.sh:work] [icons.py:HPP_HEAD]

## Interface

- Run `bash tools/icons/generate.sh` from `app/`. Python 3 and Chrome or Chromium are required. Set `CHROME` to select a browser executable. [generate.sh:chrome]
- The generated interface exposes the `Icon` enum and a centered draw function with size, ink, and stroke arguments. [icons.py:HPP_HEAD] [icons.py:HPP_TAIL]

## Invariants

- Icon fragments use a 24-unit grid. The browser samples paths into runs and simplifies those runs before sending them to the emitter. The generated enum and table retain input order. [icons.json:search] [flatten.html:pieces] [flatten.html:rdp] [icons.py:CPP_ICONS] [icons.py:HPP_TAIL]

## Side Effects

- The shell uses temporary staging and a headless browser. The emitter overwrites `app/src/orbit/icons.hpp` and `app/src/orbit/icons.cpp`. [generate.sh:work] [generate.sh:chrome] [icons.py:out]

## Verification

Run `make test` from `app/` in the native build container and preview the affected icons.
