# NOTICE

`threemf_cad` (`Blood-Libs/3mf-cad`) is an independent, clean-room pure-Blood implementation of
the **3MF (3D Manufacturing Format)** Core Specification v1.2.3 plus the Materials & Properties
and Production extensions.

## Upstream Reference Studied

- **Project:** `hannobraun/3mf-rs` (crates.io package `threemf` `0.8.2`)
  - **Repository:** <https://github.com/hannobraun/3mf-rs>
  - **Commit SHA studied:** `f4f5780791be8bc9fb06b31b31c69f09594b3eac` (`2026-12-30`, crates.io `0.8.2`)
  - **Original Author:** Hanno Braun and `3mf-rs` / Fornjot contributors
  - **Original License:** Zero-Clause BSD License (`0BSD`)

## Format Specifications Implemented

- **3MF Consortium — 3D Manufacturing Format Core Specification v1.2.3**
  (<https://3mf.io/specification/>): OPC package layout, `<model>`, `<metadata>`,
  `<metadatagroup>`, `<resources>`, `<basematerials>` / `<base>`, `<object>` (`model`,
  `solidsupport`, `support`, `surface`, `other`), `<mesh>` (`<vertices>`, `<triangles>`),
  `<components>` with 3×4 row-vector affine transforms, and `<build>` `<item>` assembly graphs.
- **3MF Materials and Properties Extension** (`xmlns:m` `<m:basematerials>` / `<m:base>`,
  `#RRGGBB` / `#RRGGBBAA` sRGB colors, `pid` / `pindex` / `p1` / `p2` / `p3` bindings).
- **3MF Production Extension** (`xmlns:p` `p:path` external `.model` part references and
  `p:UUID` identifiers on `<object>`, `<component>`, `<build>`, and `<item>`).
- **ISO/IEC 29500-2 Open Packaging Conventions (OPC)** & **PKWARE ZIP APPNOTE** (Stored &
  RFC 1951 Deflate, ZIP64, data descriptors, CRC-32, `[Content_Types].xml`, `_rels/.rels`).

This repository contains no code copied verbatim from upstream Rust sources; all Blood source files
are original implementations written in Blood `v0.0.26` and licensed under the Apache License,
Version 2.0 (see [LICENSE](LICENSE)). Interoperability test structures (`tests/model.rs`,
`tests/roundtrip.rs` from `3mf-rs`, `0BSD`) are mirrored in `threemf_tests.blood` solely to verify
format compatibility.
