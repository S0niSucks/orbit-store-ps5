# Browser Layouts and Appearance

## Overview

This package renders Crossbar, Cinema, and Panorama using the browser application's shared catalogue and action state. Appearance controls select the layout and save device-local preferences. [Shell.tsx:InterfaceShell] [Appearance.tsx:Appearance]

## Interface

- `InterfaceShell` chooses the layout from shared state, callbacks, and content slots. `Appearance` supplies inline and full-page controls, and `KeepInterface` confirms a pending switch. [Shell.tsx:ShellProps] [Shell.tsx:InterfaceShell] [Appearance.tsx:Appearance] [Appearance.tsx:KeepInterface]
- Settings expose shared sections and legacy subsection links. Crossbar and Panorama render download, library, and file views using shared data models and callbacks. Cinema exposes reusable art, stage, navigation, and row components. [SettingsPage.tsx:SettingsPage] [CrossbarDownloads.tsx:CrossbarDownloads] [CrossbarLibrary.tsx:CrossbarLibrary] [CrossbarFiles.tsx:CrossbarFiles] [PanoramaDownloads.tsx:PanoramaDownloads] [PanoramaLibrary.tsx:PanoramaLibrary] [PanoramaFiles.tsx:PanoramaFiles] [CinemaParts.tsx:CinemaStage] [CinemaParts.tsx:CinemaRows]

## Invariants

- A layout change starts a 15-second confirmation. Reverting restores the previous layout while keeping other preferences. [choice.ts:chooseInterface] [choice.ts:revertInterface]
- Download history clearing is offered for Finished and Cancelled and respects the in-progress state. Files views reuse shared action and paste eligibility. [CrossbarDownloads.tsx:CrossbarDownloads] [PanoramaDownloads.tsx:PanoramaDownloads] [CrossbarFiles.tsx:CrossbarFiles] [PanoramaFiles.tsx:PanoramaFiles]
- Keyboard navigation follows each layout's focus model. Cinema rows honor text direction. Popup movement skips disabled actions and Back restores trigger focus where available. [CinemaParts.tsx:CinemaRows] [menuKeys.ts:menuKeys]

## Side Effects

- Appearance saves preferences in browser local storage, publishes subscriber changes, and updates document-root display attributes. Confirmation temporarily locks scrolling and contains focus. [choice.ts:write] [choice.ts:publish] [choice.ts:useInterfacePrefs] [Appearance.tsx:KeepInterface]
- Views move browser focus and scroll positions, grow visible lists, and dispatch selected operations through the app's callbacks. [CrossbarList.tsx:CrossbarList] [CinemaParts.tsx:CinemaRows] [Shell.tsx:PanoramaShell] [PanoramaDownloads.tsx:PanoramaDownloads]

## Verification

Run `npm run typecheck` from the application source and `npm test` from a full source checkout. Verify keyboard focus and back navigation through each layout in the browser.
