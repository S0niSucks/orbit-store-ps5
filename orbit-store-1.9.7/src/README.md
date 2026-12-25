# Browser Interface

## Overview

The React application renders Discover, Browse, Add-ons, Library, Downloads, details, and settings using the service's catalogue and device state. [App.tsx:App]

## Interface

- The entry point loads translations before mounting the application. Store uses its own layout and [alternate layouts](./interfaces/README.md) use the shared shell state and actions. [main.tsx:loadLanguage] [App.tsx:InterfaceShell]
- `api` makes typed JSON calls to the service, `fetchArtwork` fetches cancellable artwork, and `ApiError` carries the HTTP status. Shared request and response types describe releases, jobs, device capabilities, and library state. [api.ts:api] [api.ts:fetchArtwork] [api.ts:ApiError] [types.ts:Release] [types.ts:Job] [types.ts:System] [types.ts:LibrarySnapshot]

- `useOrbit` supplies the shared service model. `useLibrary` and `useFiles` expose inventory, storage, and file operations to the layouts. [useOrbit.ts:useOrbit] [useLibrary.ts:useLibrary] [useFiles.ts:useFiles]
- `Details` shares release, destination, and delivery state across layouts. Shared job actions and file action descriptors provide availability and ordering to those views. [Details.tsx:Details] [jobs.ts:jobActions] [FileActions.tsx:fileActions]

## Invariants

- Downloads require pairing. Source acknowledgement gates catalogue screens while Library and Downloads remain accessible. Browser handoff waits for refreshed, paired state and acknowledged sources. [App.tsx:downloadsNode] [App.tsx:sourceSetupNode] [App.tsx:App]
- Browse and Add-ons maintain independent filters. Pagination resets on relevant filter, base-game, or tab changes. [App.tsx:filters] [App.tsx:browseReset]
- Link batches require HTTPS and accept up to 20 distinct links. Replacing an unfinished job's link requires one URL for the same file. [AddLinks.tsx:parseLinks] [AddLinks.tsx:linkProblem] [AddLinks.tsx:AddLinks]

- Refresh results cannot update a different pairing generation. The main catalogue cache follows the service version, catalogue revision, and source settings. [useLibrary.ts:useLibrary] [useOrbit.ts:refresh]
- Language catalogue errors fall back to English. Arabic uses right-to-left direction. [i18n.ts:loadLanguage]

## Side Effects

- Requests send paired credentials in headers. Pairing state uses local storage with a memory fallback. [api.ts:api] [api.ts:setToken]
- App navigation manages browser focus and scroll restoration. Consuming a browser handoff clears its hash. [App.tsx:open] [App.tsx:go] [App.tsx:App]
- Announcement and link views poll service status and clean up timers or ignore obsolete results on teardown. [AnnouncementNotice.tsx:AnnouncementNotice] [AddLinks.tsx:AddLinks]

- The shared models poll service state and dispatch requests for queue, library, file, and source actions. [useOrbit.ts:refresh] [useLibrary.ts:useLibrary] [useFiles.ts:useFiles]
- Language changes save browser preferences, update document direction, and reload the page. [i18n.ts:setLanguage] [i18n.ts:loadLanguage]

## Verification

Run `npm run typecheck` from the application source. Run `npm test` from a full source checkout with the browser development tests.
