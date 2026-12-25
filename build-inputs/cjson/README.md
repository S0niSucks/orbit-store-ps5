# Bundled cJSON

## Overview

This directory contains the cJSON 1.7.19 source and license used by the service build. [cJSON.h:CJSON_VERSION_PATCH] [../README.md](../README.md)

## Interface

- Parse a NUL-terminated string with `cJSON_Parse` or a known byte range with `cJSON_ParseWithLengthOpts`. Print allocated JSON with `cJSON_Print` or use caller-owned storage with `cJSON_PrintPreallocated`. [cJSON.h:cJSON_Parse] [cJSON.h:cJSON_ParseWithLengthOpts] [cJSON.h:cJSON_Print] [cJSON.h:cJSON_PrintPreallocated]
- The tree API exposes typed creation and predicates, borrowed child lookup, attachment and detachment, deep duplication, and comparison. [cJSON.h:cJSON_CreateObject] [cJSON.h:cJSON_GetArrayItem] [cJSON.h:cJSON_AddItemToArray] [cJSON.h:cJSON_DetachItemViaPointer] [cJSON.h:cJSON_Duplicate] [cJSON.h:cJSON_Compare]

## Invariants

- Array and object parsing limits nesting to `CJSON_NESTING_LIMIT`, which defaults to 1000. Parsed children retain input order. [cJSON.h:CJSON_NESTING_LIMIT] [cJSON.c:parse_array] [cJSON.c:parse_object]
- Successful direct attachment transfers node ownership to the parent. Detaching transfers the isolated node back to the caller. Referenced child lists and strings must outlive the reference, and constant keys must outlive their node. [cJSON.c:cJSON_DetachItemViaPointer] [cJSON.c:add_item_to_array] [cJSON.c:add_item_to_object] [cJSON.c:create_reference] [cJSON.c:cJSON_Delete]

## Side Effects

- Allocator hooks and parse errors are process-global. Use `cJSON_Delete` for owned trees and the matching allocator for allocated print output. [cJSON.c:cJSON_InitHooks] [cJSON.c:cJSON_GetErrorPtr] [cJSON.c:cJSON_Delete] [cJSON.c:cJSON_free]
- Preallocated printing writes into the supplied buffer and can leave a partial result on failure. Minification compacts the supplied mutable string in place. [cJSON.c:cJSON_PrintPreallocated] [cJSON.c:cJSON_Minify]

## Verification

Verify the bundled build inputs with the source bundle's checksum manifest and the application bootstrap procedure. See the [source bundle instructions](../../SOURCE-BUNDLE.md).
