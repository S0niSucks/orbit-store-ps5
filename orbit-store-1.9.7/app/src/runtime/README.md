# Native Runtime Shims

## Overview

This package supplies the PS5 app's linker-wrapped allocator, runtime entry hooks, and libc compatibility functions.

## Interface

- Linker wrappers supply allocation, reallocation, free, aligned allocation, and usable-size queries. `hui_heap_stats` reports live and peak usable bytes, owned blocks, and failed allocations through optional output pointers. [app_heap.c:__wrap_malloc] [app_heap.c:__wrap_realloc] [app_heap.c:__wrap_free] [app_heap.c:__wrap_posix_memalign] [app_heap.c:__wrap_malloc_usable_size] [app_heap.c:hui_heap_stats]
- Runtime shims supply main-return and assertion handling, temporary-file creation, and a startup gate for hiding the splash screen. [runtime_shims.c:catchReturnFromMain] [runtime_shims.c:__assert] [runtime_shims.c:mkstemps] [runtime_shims.c:hui_release_splash]

## Invariants

- One initializer publishes a process-lifetime 128 MiB heap. Calls fall back to libc while the heap is unavailable. Pointer-taking wrappers choose the allocator from the pointer's address. [app_heap.c:HUI_HEAP_SIZE] [app_heap.c:hui_heap_ready] [app_heap.c:hui_heap_owns]
- Temporary-file templates must contain six X characters before the suffix. The splash wrapper forwards the system call after explicit release. [runtime_shims.c:mkstemps] [runtime_shims.c:__wrap_sceSystemServiceHideSplashScreen]

## Side Effects

- Heap initialization maps anonymous memory. Startup rotates `app.log` to `app.prev.log` under `/download0/hui/dev` and redirects stdout and stderr when log setup succeeds. [app_heap.c:hui_heap_ready] [runtime_shims.c:hui_open_log]
- Temporary-file creation edits the caller's template and opens a new file with mode `0600`. The main-return hook logs and flushes before waiting for the shell to close the title. [runtime_shims.c:mkstemps] [runtime_shims.c:catchReturnFromMain]

## Verification

Run `make test` from `app/` in the native build container. Verify startup logging and splash behavior on PS5.
