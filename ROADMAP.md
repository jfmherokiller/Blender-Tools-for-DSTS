# Blender-Tools-for-DSTS — Roadmap

A Blender add-on for **Digimon Story: Time Stranger (DSTS)** model + animation
**import and export**, forked from
[Pherakki/Blender-Tools-for-DSCS](https://github.com/Pherakki/Blender-Tools-for-DSCS)
(Cyber Sleuth) and using the DSTS format work from
[nuffle.me/dsts-extractor](https://github.com/jfmherokiller/dsts-extractor) (MIT)
as the authoritative format reference.

Goal: a **complete set** — load Guilmon (`chr090`), edit geometry, author new
animations (e.g. ladder climb), and export back to the game's `.geom` / `.anim` /
`.nlst` formats for MVGL repacking.

## Why a fork (not the DSCS tools directly)
DSTS is a *diverged descendant* of the DSCS Media.Vision format — the DSCS
readers can't parse DSTS files. See `RE/dsts_blender_model_format_scoping.md`:
- `.nlst` = TEXT joint hierarchy (`name, hash, parent_hash, type`) — replaces binary `.name`
- `.anim` magic `80AE` (DSCS `40AE`); header diverges at offset 0x14
- `.geom` different binary header; character models ship **no `.skel`**

We keep the DSCS add-on's **Blender integration** (operators, `IntermediateFormat`,
armature/mesh build, UI, the new animation-only export path) and **replace the
binary format layer** with DSTS handling ported from `dsts-extractor`.

## Architecture

```
Blender  <-->  IntermediateFormat  <-->  DSTS format layer (NEW)
 (add-on)       (reused from DSCS)        FileReaders/FileInterfaces_DSTS
                                          ported from dsts-extractor:
                                            geom.py  -> GeomDSTS  (mesh+skin+bind)
                                            nlst.py  -> NlstDSTS  (skeleton text)
                                            anim.py  -> AnimDSTS  (80AE read)
                                            anim_write.py -> AnimDSTS (80AE WRITE)  <-- novel
```

- **Read path** already exists in `dsts-extractor` (DSTS -> glTF). Fastest import
  is `dsts export chr090` -> `.glb` -> Blender native glTF import. The add-on's
  native importer is a convenience/round-trip parity layer, ported from the same
  parsers so import and export share one format definition.
- **Write path** is the novel work. `dsts-extractor` is read-only; its reader +
  RE scripts (`scripts/anim_header.py`, `anim_layout.py`, `geom_skeleton.py`) and
  its round-trip tests are the **oracle**: we write bytes, re-read with the proven
  reader, and assert equality (byte-exact where the format allows).

## Staged plan

**Phase 0 — scaffolding (this repo bootstrap)**
- [x] Fork DSCS tools as the base; add attribution + this roadmap.
- [ ] Vendor/port `dsts-extractor` parsers into `FileReaders/DSTS/` (keep MIT headers).
- [ ] Wire a DSTS submenu (File > Import/Export > Media.Vision > DSTS ...).

**Phase 1 — Import (parity, low risk; the readers are already solved upstream)**
- [ ] `NlstDSTS` reader -> armature (bone names, hierarchy, hashes).
- [ ] `GeomDSTS` reader -> meshes, vertex weights, bind matrices, materials.
- [ ] `AnimDSTS` (80AE) reader -> NLA tracks (reuse DSCS AnimationImport shape).
- [ ] Validate against `dsts-extractor` glb for the same model (vertex/bone/keyframe parity).

**Phase 2 — Animation export (the ladder goal)**
- [ ] `AnimDSTS` writer (80AE encode): header + keyframe chunks + bone mask.
- [ ] Round-trip test: read chr090 anims -> write -> re-read -> assert equal.
- [ ] Export a hand-authored `chr090` ladder climb; MVGL-inject; test in-game.

**Phase 3 — Geometry export (full exporter)**
- [ ] `GeomDSTS` writer (mesh, vertex streams, skin, bounding data).
- [ ] `NlstDSTS` writer (skeleton text).
- [ ] Full round-trip: import chr090 -> re-export -> byte/behaviour parity.

**Phase 4 — Polish**
- [ ] Materials/shader parity (mirror dsts-viewer `notes/` cel pipeline).
- [ ] MVGL pack helper (reuse DSTSModTool / MVGL.FileLoader).
- [ ] Docs + example: "swap + climb" end-to-end.

## Ground-truth references in this workspace
- Format RE: `../RE/dsts_blender_model_format_scoping.md`, `../AnimationFixes/docs/LADDER-RE.md`
- Parsers/oracle: `../dsts-extractor` (or github.com/jfmherokiller/dsts-extractor)
## Target: Blender 3.0+ (baseline 3.0, developed/tested on 3.6 LTS)
Decided. Rationale:
- The **official blender-mcp addon** requires Blender 3.0+, so it runs natively for live
  MCP testing — no 2.80 backport needed (that backport stays a DSCS-only convenience).
- The DSCS base's 2.80-era mesh APIs (`create_normals_split`, `calc_normals_split`,
  `normals_split_custom_set`) were removed in **Blender 4.1**, so they still exist on 3.x —
  minimal API porting vs targeting 4.x.
- `dsts-extractor` `.glb` imports via Blender's native glTF importer on 3.x.
- Python note: Blender 3.0 = Python 3.9. When porting `dsts-extractor` modules (authored for
  3.12, with `X | None` signature hints), add `from __future__ import annotations` so the hints
  stay lazy strings and run on 3.9. Avoid `match`/walrus in ported hot paths only if we ever
  need <3.10, otherwise 3.10+ syntax is fine on Blender 3.3+.

`bl_info["blender"]` is set to `(3, 0, 0)`.

## Licensing / attribution
- Base add-on: MIT, per Pherakki's Blender-Tools-for-DSCS `LICENSE` (retained).
- Ported DSTS format code: MIT, (c) Nuffle (dsts-extractor) — keep MIT headers on ported files.
- Both upstreams are MIT, so this fork stays MIT; preserve both copyright notices.
