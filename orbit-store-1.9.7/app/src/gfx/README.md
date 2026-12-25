# Native Graphics

## Overview

This package records drawing commands and presents the native app's ordered graphics layers. It also supplies font measurement and layout, script shaping, offscreen rendering, and polygon triangulation.

## Interface

- `DrawList` records ordered shapes, images, text, and polygons. `Renderer` queues backdrops, lists, and glass captures before presenting to a framebuffer. `Canvas` supplies persistent offscreen drawing and texture snapshots. [draw_list.hpp:DrawList] [renderer.hpp:Renderer] [canvas.hpp:Canvas]
- `Font` loads baked glyph atlases and measures, fits, wraps, and lays out text. Script helpers shape and reorder supported right-to-left text and find line-break boundaries. [font.hpp:Font] [script.cpp:visual] [script.cpp:breaks_between]

## Invariants

- Queued draw lists must remain alive through presentation. Instances must match the shader layout, and the default virtual canvas uses a centered, letterboxed viewport. [renderer.cpp:Renderer::draw] [renderer.cpp:Renderer::present] [draw_list.hpp:Instance] [draw_list.cpp:fit_viewport] [gl_batch.cpp:kVertex]
- Borrowed font pixels need the source blob through upload. The font file uses sorted glyph and kerning tables, and the last font slot is reserved for language fallback. [font.hpp:Font::load] [font_format.hpp:Header] [gl_batch.cpp:GlBatch::set_fallback_font]
- RTL mirroring changes geometry and text anchors while keeping glyph quads readable. [draw_list.cpp:DrawList::apply] [draw_list.cpp:DrawList::text]

## Side Effects

- GL helpers create and delete textures and framebuffer resources, upload vertex data, and change drawing state during presentation. Glass capture replays preceding layers into a separate target. [canvas.cpp:Canvas::create] [canvas.cpp:Canvas::destroy] [gl_batch.cpp:GlBatch::draw] [renderer.cpp:Renderer::capture_glass]
- Triangulation appends indices to caller storage. On stalled ear clipping it retains emitted triangles, appends a fan of the remainder, and reports failure. [triangulate.cpp:triangulate]

## Verification

Run `make test` and `make preview` from `app/` in the native build container. Confirm context and display behavior on PS5.
