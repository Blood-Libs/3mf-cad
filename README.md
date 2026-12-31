# `threemf_cad`

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/3mf-cad@v0.1.0 --name threemf_cad` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Pure-Blood (`v0.0.26`) codec for the **3MF (3D Manufacturing Format)** Core Specification v1.2.3
plus the **Materials & Properties** and **Production** extensions over `[u8]`.

- **Zero capabilities (`caps: []`)** — zero I/O, zero `unsafe`, zero `extern service`, zero external dependencies.
- **Portable everywhere** — runs identically on native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown` (**0 host imports**).
- **DOM-less streaming XML & zero-copy OPC/ZIP** — scans `<vertex>` and `<triangle>` hot loops directly over `[u8]` with SIMD quote search (`std.bytes.find_byte`) and SIMD/SWAR + 128-bit Eisel-Lemire exact IEEE-754 float parsing (`std.num.parse_f64_bytes`), with `@budget(max_heap_allocs: 0)` proven for `OpcZipView`, `OpcEntryIter`, `parse_transform_bytes`, `scan_model_xml_summary`, and warmed `scan_3mf_summary`.
- **Validation & 3D geometry analytics** — enforces defensive `ThreeMfLimits` (anti-zip-bomb, bounds, nesting depth), rejects `<!DOCTYPE>` (XXE), detects component graph cycles via 3-color DFS, validates triangle indices and material references, and computes world-space AABB, signed volume, and surface area across transformed `<build>` / `<components>` assemblies.
- **Interoperable canonical Writer** — `ThreeMfWriter` produces deterministic `.3mf` OPC ZIP packages (Stored or RFC 1951 Deflate) interoperable with CAD slicers and upstream Rust `threemf 0.8.2`.

## Feature & Parity Matrix vs `threemf 0.8.2`

| Feature | `threemf_cad` (Blood `v0.1.0`) | `threemf` (Rust `0.8.2`) | Notes |
|---|---|---|---|
| OPC / ZIP container (Stored + Deflate + CRC-32) | Zero-copy `OpcZipView` + `OpcEntryIter` + ZIP64 + Data Descriptor | `zip 9` (`ZipArchive` / `ZipWriter`) | `@budget(max_heap_allocs: 0)` container walk & warm extract |
| `[Content_Types].xml` & `_rels/.rels` resolution | Full parser + target normalization & relative resolution | Hardcoded write; reads `*.model` suffix | Also supports `read_models` matching `threemf::read` |
| `<model>` unit (`micron..meter`), `xml:lang`, namespaces | Full (all 6 units + `meters_per_unit()`) | Full (6 units, `@xmlns`, `@xmlns:m`) | Rejects invalid unit & `<!DOCTYPE>` |
| `<metadata>` & `<metadatagroup>` | Top-level, object-level, and build-item metadata + `preserve` / `type` | Top-level `<metadata>` only | Full XML entity & CDATA decoding |
| `<basematerials>` & `<base>` (`#RRGGBB[AA]`) | Both Core `<basematerials>` and `<m:basematerials>` + `ColorRgba` | `<m:basematerials>` / `<m:base>` only | Writer toggle `use_material_prefix` for `threemf 0.8.2` parity |
| `<object>` (`type`, `name`, `partnumber`, `pid`, `pindex`) | All 5 `ObjectType` variants + Production `p:UUID` | `id`, `name`, `partnumber`, `pid`, `pindex` | Validates resource ID uniqueness & material bounds |
| `<mesh>` (`<vertices>`, `<triangles>`) | Full + per-triangle `pid`/`p1`/`p2`/`p3` | `Vertex(f64×3)` + `Triangle(v1..v3)` | DOM-less `[u8]` hot loop + exact IEEE-754 parsing |
| `<components>` & 3×4 affine `Transform3D` | Full + Production `p:path`/`p:UUID` + composition/determinant | `objectid` + `Option<[f64; 12]>` | Row-vector `compose`, `apply_vertex`, cycle & depth guards |
| `<build>` `<item>` & multi-model Production packages | Full (`ThreeMfPackage`, `add_sub_model`, `p:UUID`) | `objectid`, `transform`, `partnumber` | Supports primary + auxiliary `.model` parts |
| Structural validation & 3D geometry | `validate_model`, `mesh_stats`, `model_build_stats` (AABB, volume, area) | Not implemented | 3-color DFS cycle check + anti-zip-bomb `ThreeMfLimits` |
| Zero-allocation streaming summary | `scan_model_xml_summary` & warm `scan_3mf_summary` | Not implemented | Proven `@budget(max_heap_allocs: 0)` |

## Quick Start

```blood
namespace example

pub fn create_validate_and_measure() -> threemf_cad.ModelSummary fails { threemf_cad.ThreeMfError } {
    let model: threemf_cad.Model = threemf_cad.Model.new()
    model.unit = .Millimeter
    model.metadata.push(threemf_cad.MetadataEntry { name: "Title", value: "Bracket" })

    let mesh: threemf_cad.Mesh = threemf_cad.Mesh {
        vertices: [
            threemf_cad.Vertex { x: 0.0, y: 0.0, z: 0.0 },
            threemf_cad.Vertex { x: 10.0, y: 0.0, z: 0.0 },
            threemf_cad.Vertex { x: 0.0, y: 10.0, z: 0.0 },
            threemf_cad.Vertex { x: 0.0, y: 0.0, z: 10.0 },
        ],
        triangles: [
            threemf_cad.Triangle.new(0u32, 2u32, 1u32),
            threemf_cad.Triangle.new(0u32, 1u32, 3u32),
            threemf_cad.Triangle.new(0u32, 3u32, 2u32),
            threemf_cad.Triangle.new(1u32, 2u32, 3u32),
        ],
    }
    model.objects.push(threemf_cad.Object { id: 1u32, mesh: .Some(move mesh) })
    model.build_items.push(threemf_cad.BuildItem {
        object_id: 1u32,
        transform: .Some(threemf_cad.Transform3D.translation(5.0, 0.0, 0.0)),
    })

    let bytes: Vec<u8> = threemf_cad.write_3mf(model)?
    let parsed: threemf_cad.Model = threemf_cad.read_and_validate_primary_model(
        bytes.view_of(),
        threemf_cad.ThreeMfLimits.default(),
    )?
    threemf_cad.model_build_stats(parsed, threemf_cad.ThreeMfLimits.default())?
}
```

## Public API Overview

- **Errors & Limits (`error.blood`):** `ThreeMfError`, `ThreeMfLimits` (`default`), XML/OPC namespace constants (`NS_CORE`, `NS_MATERIAL`, `NS_PRODUCTION`, `REL_TYPE_3DMODEL`, `CONTENT_TYPE_3DMODEL`, `CONTENT_TYPE_RELS`).
- **Model & Math (`model.blood`):** `Unit`, `ObjectType`, `ColorRgba`, `Transform3D` (`identity`, `translation`, `scale`, `from_array`, `to_array`, `apply_vertex`, `compose`, `determinant`), `Vertex`, `Triangle`, `Mesh`, `Component`, `BaseMaterial`, `BaseMaterialsGroup`, `MetadataEntry`, `Object`, `BuildItem`, `Model`, `PackageModel`, `OpcContentType`, `OpcRel`, `ThreeMfPackage`, `Aabb3D`, `MeshStats`, `ModelSummary`.
- **OPC / ZIP (`zip_opc.blood`):** `ZipMethod`, `OpcEntry`, `OpcZipView` (`parse`, `entries`, `find_entry`), `OpcEntryIter`, `OpcScratch`, `extract_entry_into`, `extract_entry`, `opc_normalize_path`, `opc_resolve_target`, `opc_path_eq_ignore_ascii_case`, `is_model_entry_name`, `ZipBuilder`.
- **Streaming XML (`xml_parser.blood`):** `parse_model_xml`, `scan_model_xml_summary`, `parse_content_types_xml`, `parse_rels_xml`, `parse_transform_bytes`, `unescape_xml_to_str`.
- **Validation & Geometry (`geometry.blood`):** `validate_model`, `mesh_aabb`, `mesh_signed_volume`, `mesh_surface_area`, `mesh_stats`, `model_build_stats`.
- **Readers (`reader.blood`):** `read_package`, `read_package_with_limits`, `read_models`, `read_models_with_limits`, `read_models_with_scratch`, `read_models_with_buffers`, `read_primary_model`, `read_primary_model_with_limits`, `read_and_validate_primary_model`, `scan_3mf_summary`.
- **Writers (`writer.blood`):** `WriteOptions`, `ThreeMfWriter` (`new`, `set_compression`, `set_model_path`, `set_use_material_prefix`, `add_sub_model`, `finish`), `write_model_xml_into`, `write_model_xml`, `write_3mf`, `write_3mf_with_options`, `write_mesh_3mf`.

## Known Limitations

- Advanced 3MF extensions beyond Core + Base Materials + Production (`colorgroup`, `texture2d` / `texture2dgroup`, `composite`, `beamlattice`, `slicestack`) are skipped safely during parsing and not yet represented as dedicated typed structures in v0.1.0.
- `model_build_stats` resolves local `<component objectid="...">` references within a single model; cross-part `p:path` sub-models are decoded into `ThreeMfPackage.models` and validated individually.
- Encrypted or multi-disk ZIP containers are explicitly refused (`ZipUnsupportedFeature`).

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

## License

Apache-2.0 — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
