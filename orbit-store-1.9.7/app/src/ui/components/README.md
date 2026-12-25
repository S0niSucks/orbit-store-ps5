# Native UI Components

## Overview

Reusable controls, selection lists, charts, layout widgets, and overlays share the native app's theme, input, drawing, and feedback interfaces.

## Interface

- Components expose style, virtual-pixel bounds, per-frame updates, and drawing to a `Canvas`. Interactive controls handle a focused `InputFrame` and report an `Event`. [component.hpp:Canvas] [component.hpp:Event] [component.hpp:ComponentStyle] [button.hpp:PushButton] [accordion.hpp:Accordion]
- `FocusGroup` manages directional navigation over registered rectangles. `Dialog` and `CoachMark` expose modal actions. Common components include buttons, choices, cards, charts, detail lists, and carousels. [focus_group.hpp:FocusGroup] [dialog.hpp:Dialog] [coach_mark.hpp:CoachMark] [choice.hpp:ChoicePicker] [card.hpp:Card] [chart.hpp:BarChart] [detail_list.hpp:DetailList] [carousel.hpp:Carousel]
- `GridView` owns card items or requests virtual cells from the caller. `Form` exposes ID-addressed rows for controls and read-only values. [grid.cpp:GridView::set_items] [grid.cpp:GridView::set_count] [form.cpp:Form::add]

## Invariants

- Focus IDs must be unique and nonnegative. A focus scope restricts eligible elements and restores focus when popped. [focus_group.hpp:FocusItem] [focus_group.hpp:FocusGroup::push_scope]
- Route all input to an open modal and draw its overlay after underlying content. Dialogs prefer a nondestructive initial answer when one is available. [dialog.hpp:DialogContent] [dialog.hpp:Dialog] [coach_mark.hpp:CoachMark::handle]
- Disabled choices can retain focus while refusing activation. Button groups report activation in action mode and changes in selection modes. [choice_group.hpp:ChoiceGroup] [calendar.hpp:Calendar] [button_group.hpp:GroupMode]
- Bracket scroll-area content with `begin` and `end` to balance the canvas clip and transform. Detach the notification centre from its stack before destroying it. [scroll_area.hpp:ScrollArea::begin] [scroll_area.hpp:ScrollArea::end] [notification_center.hpp:NotificationCenter::attach]
- Holding a button requires held input each frame. Releasing it or losing focus disarms activation and drains progress. [hold_button.cpp:HoldButton::handle] [hold_button.cpp:HoldButton::update]
- Replacing table rows preserves selection and focus for matching row IDs. [table.cpp:Table::set_rows]

## Side Effects

- Handlers can change selection or focus, record cues, and request animation or rumble through frame feedback. [component.hpp:refuse] [button.hpp:PushButtonStyle] [button_group.hpp:SplitButton::choice]
- Draw helpers append geometry to the supplied canvas. Some components use measurements from drawing to settle subsequent layout. [card.hpp:draw_card] [detail_list.hpp:DetailList::measure] [detail_list.hpp:DetailList::lines_] [breadcrumb.hpp:Breadcrumb::Segment]
- Keyboard edits call input callbacks and record text or deletion counts. Notification timers promote queued entries in order and call departure callbacks after traversing the stack. [keyboard.cpp:Keyboard::emit] [notification.cpp:NotificationStack::update]

## Verification

Run `make test` and `make preview` from `app/` in the native build container.
