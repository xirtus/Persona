# Super Persona

> **Current status — Super Persona (December 2026).** Super Persona is the name of the pure-Rust standalone rewrite this repository describes. The working implementation is currently developed in the Foreplay checkout (`crates/foreplay-persona`, `crates/super-persona`, and the Editor/Render/Player/Harness integrations). This repository remains the public project page until the standalone source tree is moved here. Revisions, body controls and cross-app paths are working; visual parity, the complete authoring surface and GPL release clearance are still in progress. This is not yet a full MetaHuman replacement.
>
> **Companion runtime repository:** standalone GPL-3.0 code for `foreplay-people`, `foreplay-anatomy`, `foreplay-motion`, and `genny-tissue` lives at [xirtus/genny](https://github.com/xirtus/genny) (the `foreplay-physiology` sync there is queued next).


**A native Rust studio for creating, studying, and animating digital humans.**

Build a character from an editable human base, a drawing or scan, a Humanoit project, or a MetaHuman export. Work on anatomy, expressions, strand grooms, and fitted clothing in one character document. Open the same character in [Polymour](https://github.com/xirtus/polymour) for geometry work and in [Foreplay](https://github.com/xirtus/Foreplay) for scene placement, animation, and runtime preview.

Persona starts with the workflows that make [Humanoit](https://github.com/azakhary/humanoit) useful and aims for the character fidelity and animation depth of [MetaHuman](https://www.metahuman.com/). This repository is the home of the standalone rewrite. Working prototypes live in Foreplay's Persona Studio. The standalone app and end-to-end feature parity are in development.

## Visual previews

![Freckled Woman and Runway Woman — Humanoit skin preview](assets/super-persona/humanoit-tripo-skin-detail.png)

*Freckled Woman and Runway Woman — the newer Humanoit skin preview.*

These are validation looks, not shipping assets. Source terms remain with the local Tripo/Humanoit study.

## The studio

| Workspace | What you can build |
| --- | --- |
| **Character** | Realistic and stylized starters, independent head and body identities, pinned measurements, asymmetrical sculpting, detailed hands and feet, and fitting from drawings, photos, scans or generated meshes. |
| **Life drawing** | A calibrated full-body viewport with orthographic and perspective cameras, neutral clay, silhouettes, landmarks, and separate skeletal and muscular overlays. Inspect shoulder, elbow, wrist, hip, knee and foot articulation in standing, seated and weight-bearing poses. Toggle garments and groom independently to study the surface. |
| **Face and materials** | Regional facial sculpting, expression poses, blink and gaze, lip seal and speech shapes, separately fitted eyes and mouth, skin layers, makeup, and inspectable wrinkle and pore response. |
| **Groom** | A reusable library with scalp-root painting, guide curves, lock editing, comb, trim, dye, clumping, collision and dynamics. Render strands for close work and bake cards or proxies for gameplay. |
| **Wardrobe** | Editable patterns and seams, fabric materials, layered outfits, body-specific sizing and drape. Inspect clearance, strain and contact while the pose and proportions change. |
| **Performance** | Pose libraries, body and facial retargeting, synchronized speech and clips, and imported performance capture. Inspect LODs, morphs, corrective shapes and playback before publishing. |

The interface follows Foreplay's **Studio Obsidian & Chroma** palette and the [SexOS Silk desktop](https://sexos.dev/). Use a large, color-managed viewport with direct manipulation, a dockable library and inspector, and a pose and timeline area. Keep commands, shortcuts, numerical controls, comparison views, and undo consistent across hosts. Give the geometry, lighting, and status room to read at both portrait and full-body scale.

## One character across the toolchain

```mermaid
flowchart LR
    H[Humanoit projects and groom files] --> P[Persona character document]
    M[MetaHuman Creator DCC export] --> P
    G[Meshy, Tripo and scans] --> P
    P <-->|Sculpts, garments, UVs and mesh deltas| Y[Polymour]
    P <-->|Geometry, grooms and baked simulation| D[Blender and Houdini]
    P -->|Published rig, materials, clips and LODs| F[Foreplay Editor and Player]
    A[Agent via MCP] <-->|Inspect, propose, validate and apply| P
```

- **Humanoit** is the first workflow and source-asset reference. Bring in authorized rigged GLBs first, then retain editable `.humanoit`, `.hair`, `.face`, and `.body` state where their schemas and asset terms allow it. Keep original source files and show what transferred, including rigs, materials, wardrobe, grooms, and format-specific losses.
- **MetaHuman** authoring stays in the user's Unreal installation. A **Send to Persona** bridge can call Epic's official DCC export. Persona will use MIT-licensed OpenRigLogic for head and body DNA and the original rig outputs. Preserve separately exported materials, wardrobe, grooms and clips with their source terms. Provide a geometry or baked-animation handoff for portable editing. [Creator export](https://dev.epicgames.com/documentation/metahuman/metahuman-creator-export-tool-in-unreal-engine) · [OpenRigLogic](https://www.metahuman.com/devkit) · [Epic licensing](https://www.metahuman.com/license)
- **Original Persona humans** will use Apache-2.0 [Momentum Human Rig](https://github.com/facebookresearch/MHR) as the first native topology and rig basis. Build distinct identities, surface anatomy, materials and grooms on top. Use licensed MPFB2 data as a fitting, garment and speech-shape reference and transfer it with explicit topology correspondence. [MakeHuman Community CC0 packs](https://static.makehumancommunity.org/assets/assetpacks/index.html)
- **Polymour** edits surfacing, topology, UVs, patterns, and corrective shapes. Bind an edit to a character part, its source revision, and its topology. Preserve the rig for compatible mesh edits, and validate a fit and weight transfer before publishing a retopologized asset. Foreplay consumes that same published revision through its asset and scene systems.
- **Blender and Houdini** handle specialist sculpting, retopology, dressing, grooming and offline baking. Use standard interchange or the upstream MetaHuman DCC tooling where it supplies the needed fidelity. Track round trips by component. [Houdini Character Rig](https://dev.epicgames.com/documentation/metahuman/metahuman-character-rig-sop-in-houdini)
- **Our agent, Meshy, and Tripo** use the same document commands and import checks as artists. An agent can inspect a revision, propose edits, run a fit, and show the resulting diff before apply. OSC controllers can move the same controls live in the viewport, and Foreplay's Persona Studio now exposes live whole-body physiology (`LivingBody` / `FlexingBody` vitals, activity presets, altitude/fear, per-joint fatigue, and an opt-in `RegionalPlugin` / `PelvicTissueDrive` slot) alongside an Instinct `.fipack` (`FPACK01` / `FPACK02`) OSC/MIDI bus router (`/rig/biped/core`, `/rig/biped/aux`, `/rig/biped/anatomy`, `/rig/quadruped`, `/rig/arachnid`) with strict `RigClass` isolation (`xirtus/Foreplay#458`, `xirtus/Foreplay#462`). Provider jobs produce external assets that Persona can preserve as rigged imports or fit onto a native character. [Live controls, starter cast, and photo fitting](docs/realtime-control.md) · [Meshy API](https://docs.meshy.ai/en/api/v2/rigging) · [Tripo API](https://developers.tripo3d.ai/en/docs/introduction)

## Native on SexOS, portable elsewhere

The Rust character core owns geometry and rig evaluation, authoring commands, undo, asset references, and deterministic cooked data. Persona, Polymour, and Foreplay share a versioned character schema and one published revision per instance. Source assets remain immutable and edits are expressed as parameters, attachments, or deltas against known geometry.

On **SexOS**, use Silk for windows and studio surfaces, typed XIPC messages across protection domains, and revocable capability handles for shared geometry, textures, and GPU resources. Pass mesh revisions and handles between Persona, Polymour, and Foreplay. Native file access and service capabilities belong in the platform adapter. On **macOS, Windows, and Linux**, provide the same document behavior through the host windowing, filesystem and wgpu backends. On **the web**, use WebGPU and portable cooked assets, with explicit fallbacks for native solvers and DCC tools. Each backend needs measured conformance and performance receipts. [SexOS native architecture](https://sexos.dev/) · [Foreplay](https://github.com/xirtus/Foreplay)

## Recent engine milestones (December 21–23, 2026)

Landed on [Foreplay](https://github.com/xirtus/Foreplay) `master`:

- **Whole-body physiology (`foreplay-physiology`, GPL-3.0-only, `#417`, `#424`, `#426`):** closed-loop circulation, blood gases, breathing, and three-compartment muscle fatigue checked against published measurements ([docs/people/physiology.md](https://github.com/xirtus/Foreplay/blob/master/docs/people/physiology.md)). `LivingBody` bridges the model both ways to `foreplay-skin`'s `Vitals` (including sweat draining blood volume). With the `people` feature, `FlexingBody` drives `Jiggle` tension through `MuscleRig`, so tensed flesh swings less and tired flesh swings more while fat stays unaffected.
- **Muscle rig holds and exercise loads (`#429`):** added hip flexors (18 muscle groups), floor-pushing hand loads (push-ups), seated/lying loads, bracing along the floor, locked straight knees and elbows, and the elbow triceps lever ([docs/people/inner-body.md](https://github.com/xirtus/Foreplay/blob/master/docs/people/inner-body.md)). Tested across curls, push-ups, sit-ups, and five yoga holds; the guide notes where static-load assumptions still over-estimate endurance.
- **Two-person interactions (`#432`):** procedural wave, handshake, hug, hold hands, talk, and argue (`foreplay_motion::duo`, `foreplay_people::together`), fitting palms onto skin across differing builds without clips.
- **Wardrobe and robe stability (`#397`, `#403`, `#406`, `#445`):** live-moving sewn clothes via `Ready`, occasion-based wardrobe slots with saved choices, gentle swimwear hem pressing, and robe hem clamping that clears downward velocity when ground rises (`crates/foreplay-persona/src/robe.rs` in `#445`).

## Quality gates

1. **Prove the reference transfer.** Open a real Humanoit starter and an official MetaHuman DCC export. Measure geometry, texture and rig coverage against the source. Match front, side and three-quarter views. Check hair color, silhouette and fringe, garment fit, blink, gaze, lip seal and the neck seam.
2. **Close authoring parity.** Make the Humanoit workflows available from one editable character page, including save and reopen, reference fitting, grooming, sewing, cloth inspection, animation and portable export. Validate imported MetaHuman joints, correctives, morphs, maps, and LODs against OpenRigLogic.
3. **Advance original anatomy.** Compare independent identities in neutral clay and posed views under fixed cameras. Check joint landmarks, scapula and shoulder rhythm, hand and foot structure, compression and soft-tissue behavior. Baseline anatomy before tuning lighting, skin detail or hair.
4. **Measure the integrations.** Verify the same revision in Persona, Polymour, and Foreplay. Measure pose error, LOD transitions, GPU time, memory and transfer cost across SexOS and portable backends. Keep agent edits inspectable and reversible.

See the [Humanoit capability inventory](docs/humanoit-parity.md) for package provenance and workflow tests, and [Persona release readiness](docs/release-readiness.md) for the current sandbox, live control status, and release gates. Runtime code shared with Foreplay must preserve its MPL-2.0 boundary. Editor integrations retain their applicable licenses, and source assets carry their own notices and terms.
