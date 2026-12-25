# Native UI Primitives

## Overview

This directory provides theme tokens, widget drawing, text and controller hints, animation helpers, and per-frame feedback for the native app.

## Interface

- `themes()` returns the built-in theme catalogue in display order. `Painter` draws themed panels, controls, and text from caller-supplied bounds and state. [theme.hpp:Theme] [theme.cpp:themes] [widgets.hpp:Painter] [widgets.cpp:Painter::button]
- `Fonts` groups font roles, and glyph helpers measure and draw controller hints. Motion helpers expose springs, scrolling, and pulses. [fonts.hpp:Fonts] [glyphs.hpp:Hint] [glyphs.cpp:measure_hints] [glyphs.cpp:draw_hints] [motion.hpp:SpringRect] [motion.hpp:Scroller] [motion.hpp:Pulse]
- The component umbrella exposes the reusable [control, layout, overlay, and navigation widgets](./components/README.md). [components.hpp:ui/components/component.hpp]

## Invariants

- The caller owns widget values, input, and animation state. Text measurement uses the same font choices and transformations as drawing. [widgets.hpp:Painter] [widgets.cpp:Painter::heading_width] [widgets.cpp:Painter::body_width]
- Controller-hint layout and drawing share measurements. Reduced-motion confetti uses fewer particles and skips spin and flip. [glyphs.cpp:measure_hints] [glyphs.cpp:draw_hints] [confetti.cpp:Confetti::burst]

## Side Effects

- Painter, font, and hint helpers append drawing commands to the supplied draw list. [widgets.cpp:Painter::fill] [fonts.hpp:text] [glyphs.cpp:draw_hints]
- Feedback accumulates cue and rumble requests for the frame loop to play. Confetti updates its particle collection as frames advance. [feedback.hpp:Feedback::play] [feedback.hpp:Feedback::rumble] [feedback.hpp:Feedback::clear] [confetti.cpp:Confetti::update]

## Verification

Run `make test` and `make preview` from `app/` in the native build container.
