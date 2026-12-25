# Native App Build Tools

## Overview

These scripts prepare native and host dependencies, package the TV app, validate its assets, and run host previews and tests.

## Interface

- The package build selects Folder, Ffpkg, Ffpfsc, or All. The staging script accepts a payload ELF or `none` and a destination directory. [build.sh:format] [stage-payload.sh:payload]
- Presentation validation reads `sce_sys` by default. Package verification opens the built FFPKG and checks its executable, payload, metadata, and translations against the intended inputs. [validate-assets.sh:asset_directory] [verify-package.sh:image] [verify-package.sh:digest] [verify-package.sh:param]
- [Font baker](./font-baker/README.md) generates signed-distance-field atlases. [Icon generator](./icons/README.md) converts icon fragments into drawing tables.

## Invariants

- Payload staging requires an ELF no larger than 64 MiB and an embedded Orbit service version. The linked OpenGL SDK and host GoogleTest source use pinned verification inputs. [stage-payload.sh:version] [fetch-opengl-sdk.sh:manifest_sha256] [setup-test-dependencies.sh:hash]
- The package verifier compares the extracted and staged binaries to the expected build inputs. It requires a resolved source commit before recording success. [verify-package.sh:digest] [verify-package.sh:source]

## Side Effects

- The package build recreates the title's distribution directory and writes its artifacts. The staging script replaces its staging directory before validating the payload. [build.sh:app] [stage-payload.sh:stage]
- Host preview writes PNGs. The verifier uses temporary extraction storage and writes `build/package-verification.json` on success. [preview.sh:output] [verify-package.sh:temporary] [verify-package.sh:record]

## Verification

Run `make test` from `app/` in the native build container. Use `bash tools/verify-package.sh` in that container after producing an FFPKG.
