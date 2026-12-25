# Service Build and Release Tools

## Overview

These tools assemble service build inputs, validate and compile catalogue data, generate assets and translations, and stage release artifacts.

## Interface

- `tools/bootstrap.py` prepares the cached cJSON and CA inputs. `catalog.py` provides metadata, verify, build, and check commands. The npm scripts expose the supported catalogue build and check entry points. [bootstrap.py:FILES] [bootstrap.py:ca] [catalog.py:main] [../package.json:scripts.catalog:build] [../package.json:scripts.catalog:check]
- `node tools/i18n.mjs extract` refreshes English keys. `node tools/i18n.mjs check` validates translations. `npm run release:package` stages the release bundle, with `--review` available for review staging. [i18n.mjs:extract] [i18n.mjs:check] [package-release.mjs:--review] [../package.json:scripts.release:package]

## Invariants

- Bootstrap checks the pinned cJSON sources. Catalogue compilation requires unique identities and download URLs, consistent platforms and formats, and at least one verified option per game. [bootstrap.py:FILES] [catalog.py:compile_catalog] [catalog.py:download_suffix]
- Translation checks compare keys, plural forms, and placeholders. Release staging validates version and source agreement, artifact hashes and freshness, and the required release gates. [i18n.mjs:check] [package-release.mjs:checkRelease] [package-release.mjs:validateArtifacts] [release-artifacts.mjs:validateArtifacts]

## Side Effects

- Bootstrap populates `.deps`. Embedding tools generate headers for browser assets, catalogue data, translated messages, and launcher configuration. [bootstrap.py:FILES] [embed.py:out] [embed-messages.py:out] [embed-launcher.py:out]
- Catalogue build writes compiled snapshots. Release staging recreates its selected output directory and copies binaries, source, notices, feed data, and checksums into it. [catalog.py:main] [package-release.mjs:out]

## Verification

Run `npm run catalog:check` from the prepared application source. Run `npm run test:catalog` from a full source checkout. See the [build guide](../BUILDING.md) for build prerequisites and release verification.
