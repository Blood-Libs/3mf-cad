# Changelog

All notable changes to `threemf_cad` (`Blood-Libs/3mf-cad`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Zero-copy OPC / ZIP container codec (`zip_opc.blood`):**
  - Zero-allocation `OpcZipView.parse` and `OpcEntryIter` supporting Stored (method 0), RFC 1951 Deflate (method 8), ZIP64 EOCD/Locator/extra fields, bit-3 Data Descriptors, overlap detection, IEEE CRC-32 verification, and anti-zip-bomb `ThreeMfLimits`.
  - Reusable `OpcScratch` decompression (`extract_entry_into`), OPC path normalization & relative target resolution (`opc_normalize_path`, `opc_resolve_target`), and deterministic `ZipBuilder`.
- **3MF Core Spec v1.2.3 + Materials & Production data model (`model.blood`, `error.blood`):**
  - All 6 `Unit` variants (`Micron`..`Meter` + `meters_per_unit()`), all 5 `ObjectType` variants, `#RRGGBB`/`#RRGGBBAA` `ColorRgba`, 12-float row-vector affine `Transform3D` (`apply_vertex`, `compose`, `determinant`), `Vertex`, `Triangle` (with `pid`/`p1`/`p2`/`p3`), `Mesh`, `Component` (`p:path`, `p:UUID`), `BaseMaterialsGroup`, `MetadataEntry`, `Object`, `BuildItem`, `Model`, `ThreeMfPackage`, `Aabb3D`, `MeshStats`, and `ModelSummary`.
- **High-speed DOM-less streaming XML parser (`xml_parser.blood`):**
  - Specialized `[u8]` hot loops for `<vertices>` and `<triangles>` using SIMD `std.bytes.find_byte`, `std.num.parse_f64_bytes`, and inline ASCII integer parsing with zero per-attribute string allocations.
  - Supports UTF-8 BOM, comments, PIs, CDATA, XML entities (named + numeric character refs), both bare `<basematerials>` and `<m:basematerials>`, `<metadatagroup>`, OPC `[Content_Types].xml` / `_rels/.rels`, unknown extension skipping, and `<!DOCTYPE>` XXE rejection.
  - Zero-allocation streaming summary scanner (`scan_model_xml_summary`).
- **Validation & 3D geometry analytics (`geometry.blood`):**
  - `validate_model` checking positive unique resource IDs, finite coordinates & transforms, triangle index bounds & non-degeneracy, material index bounds, build/component target existence, and 3-color DFS cycle & max-depth checks.
  - `mesh_aabb`, `mesh_signed_volume`, `mesh_surface_area`, `mesh_stats`, and recursive `model_build_stats` composing item & component transforms.
- **Canonical Writer & High-level Readers (`writer.blood`, `reader.blood`):**
  - `ThreeMfWriter` (`write_3mf`, `write_3mf_with_options`, `write_mesh_3mf`, `add_sub_model`) emitting deterministic OPC ZIP packages with shortest round-trip float formatting and optional `<m:basematerials>` compatibility mode.
  - `read_package`, `read_models`, `read_models_with_buffers`, `read_primary_model`, `read_and_validate_primary_model`, and zero-alloc warm `scan_3mf_summary`.
- **Verification suite (`threemf_tests.blood`, `property_tests.blood`):**
  - 35 tests passing on the Blood BIR VM (`failed=0`, `refused=0`, `0 lint findings`), including `@budget(max_heap_allocs: 0)` proofs for `OpcZipView`, `scan_model_xml_summary`, and warmed Stored/Deflated `scan_3mf_summary`, upstream `3mf-rs` parity tests, `std.Tape` property round-trip tests, and fuzz zero-trap tests.
