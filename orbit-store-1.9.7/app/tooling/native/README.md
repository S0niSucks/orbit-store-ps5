# Native Build Format Tools

## Overview

These sources implement the host-side ELF tooling and the startup code linked into the native application.

## Interface

- `ps5-native-tool` inspects build artifacts and converts a linked PIE using public SDK import stubs. `libc-builder` produces the build runtime from its ABI manifests. [native_app_builder.cpp:main] [native_app_builder.cpp:link_command] [libc_builder.cpp:main]
- The ELF readers expose validated relocatable objects, linked images, and SDK stub metadata. The linker script defines the intermediate image layout. [elf_object.hpp:read_object] [elf_object.hpp:read_image] [elf_object.hpp:read_stub] [ps5-pie.ld:OUTPUT_FORMAT]

## Invariants

- Readers check ELF class, byte order, table bounds, and applicable symbol data. Native module conversion requires a provider for every declared dependency and import. [elf_object.cpp:sections] [elf_object.cpp:read_image] [sce_module_writer.cpp:write_executable]
- The runtime builder checks the ABI manifest and verifies output metadata before writing. Startup runs preinitializers, initializers, and finalizers in their defined order. [libc_builder.cpp:read_api_surface] [libc_builder.cpp:verify_runtime] [app_crt.cpp:_start] [app_crt.cpp:_fini]

## Side Effects

- Host commands read build inputs and write an output file only when requested. Inspection prints metadata. [native_app_builder.cpp:self_command] [native_app_builder.cpp:write_file] [libc_builder.cpp:write_file]
- The startup entry initializes the application environment, invokes `main`, and runs the return hook before exiting. [app_crt.cpp:_start]

## Verification

Run `make libc` from `app/` in the native build environment to verify the generated runtime. Use the package verification in the [build guide](../../README.md#build) for the app artifact.
