# Humanoit capability and package inventory

The reference is [`azakhary/humanoit` at `29ef3b4d`](https://github.com/azakhary/humanoit/tree/29ef3b4d429ff6211194d36fe369158e784d0e1c). Companion 1.1 was installed locally from the official manifest. The editor opened Petite 01 and showed the verified Shadow Blonde · Layered Waves style in its library. Keep the installed content through the source application or user exports under the applicable terms. This inventory tracks behavior and interchange for the Rust rewrite.

## The installed character

| Source | Contents | Persona acceptance |
| --- | --- | --- |
| **Humanoit Starter** | Editable Petite and Anime body recipes, Neutral and Anime face recipes, hand and foot profiles, pose and look presets, individual garments and six After Hours looks. | Open a complete character offline with editable parts, swap one part or one outfit, refit on body changes, and save and reopen with undoable edits. |
| **Companion character pack** | Prepares the head and body meshes, DNA, rig, fitting and shading tables from pinned Epic Unreal Engine 5.9 dependencies. Optional landmarks and a facial anatomy package come from other publishers. The documented legacy body path uses Meta's MHR. | Calculate source-specific asset and rig coverage, preserve the source data, and expose the imported revision without assigning it Persona's native identity controls implicitly. |
| **Sora 05** | Optional face and appearance settings. | Preserve preset inputs and bake or remap supported material and expression data explicitly. |
| **Shadow Blonde · Layered Waves** | Optional 20,000-strand style with authored locks and painted roots. The style package contains a description, binary strand data and a terms notice. | Import the actual style under its package terms, preserve root placement, guide shape and strand color, display it on the reference character, and retain an editable representation separate from its GLB cards. |
| **Soft Porcelain** | Three skin maps under the MIT notice. | Preserve color, roughness or bump interpretation, normals, UV alignment and the notice. |
| **Private and optional content** | Some character faces, textiles, motion, and photo-to-hair models use separate conditions. | Don’t assume library access conveys redistribution rights. Store asset provenance, licenses and import diagnostics alongside each user's project. |

[Humanoit package inventory](https://github.com/azakhary/humanoit/blob/29ef3b4d429ff6211194d36fe369158e784d0e1c/docs/packages.md) · [Humanoit notices](https://github.com/azakhary/humanoit/blob/29ef3b4d429ff6211194d36fe369158e784d0e1c/LICENSES.md) · [Content library terms](https://humanoit.dev/licenses/index.html#library)

## Workflow parity tests

| Workflow | Humanoit behavior to reproduce in Persona |
| --- | --- |
| First launch and library | A local asset catalog with verified packages, working offline after installation. Open and duplicate a draft, browse thumbnails, and inspect which optional resources are available. Keep asset sources independent of the app installer. |
| Projects and undo | Save, reopen, duplicate, and recover a character document with face and body state, wardrobe, grooms, clips and references. Preview a proposed edit and undo and redo it as one operation. |
| Identity and fit | Adjust measured proportions, pin dimensions, fit a head or body from references using paired landmarks, and inspect facial contour, extremity fit, floor contact and measured deviations. Offer clay, wireframe, rig and reference views. |
| Surface appearance | Author iris, sclera and tear film, brow and lash color, teeth and gums, skin detail, makeup, lips, nails, and material overrides using geometry and controls that respond to pose. |
| Groom authoring | Open, create, comb, trim, part, curl, recolor and save a style. Maintain root attachment and lock identity during face edits. Compare viewport strands with game-ready cards and verify clipping with headwear and layered clothing. |
| Wardrobe | Draw or import patterns, sew seams, fit garments to multiple shapes, adjust ease and clearance, apply a layered outfit, and inspect strain and contact. Preserve options to pull, pin and re-simulate a fit. |
| Pose, dynamics and animation | Edit body and facial poses, lips and gaze, play and freeze animation, preview cloth and groom dynamics, and produce portable clips or baked results. |
| Export | Support editable project and component state, rigged GLB and posed OBJ, portable rig and facial shapes, measurements CSV, maps and viewport PNG. Keep exported textures and the original project linked to their respective revisions. |
| Companion and agent | Offer the same workspace automation through an explicit local session with proposals, recovery, and measured fit results. Use platform services or opt-in workers for conversion, local speech and simulation. Keep provider jobs and consent separate from local document edits. |

[Editor guide](https://github.com/azakhary/humanoit/blob/29ef3b4d429ff6211194d36fe369158e784d0e1c/docs/editor.md) · [Reference fitting](https://github.com/azakhary/humanoit/blob/29ef3b4d429ff6211194d36fe369158e784d0e1c/docs/reference-fit.md) · [Groom guide](https://github.com/azakhary/humanoit/blob/29ef3b4d429ff6211194d36fe369158e784d0e1c/docs/hair.md) · [Browser and MCP](https://github.com/azakhary/humanoit/blob/29ef3b4d429ff6211194d36fe369158e784d0e1c/docs/browser-and-mcp.md) · [Companion guide](https://github.com/azakhary/humanoit/blob/29ef3b4d429ff6211194d36fe369158e784d0e1c/docs/companion.md)

## Verified import prototype

- The Foreplay Studio preview opened a locally exported **Petite-01 GLB** with nine meshes and three skins. This file contains the character surface, eyes and mouth, brow and lash meshes, fitted hair cards, and layered garment materials. Polymour's geometry importer opened the same file as nine mesh objects, one consolidated armature, and 14 images. The initial Foreplay preview loaded body and wardrobe geometry. Preserving hair-card vertex colors, anisotropy, normal maps, transformed fabric UVs, and the original `.hair` strands are distinct fidelity checks.
- The same tool inspected four local MetaHuman `.mhpkg` archives. An official Unreal 5.9 DCC run on a staged Halloween asset wrote original head and body DNA. The headless Unreal texture graph failed to write maps. OpenRigLogic converted the two exported DNA streams into a 10-mesh neutral preview, which Foreplay rendered. Full material playback, RigLogic animation, grooms and wardrobe attachments require additional gates.
- Persona's native topology candidate is Meta MHR v1.2.2 LOD 1. The published common and LOD archive digests and licenses were checked locally. LOD 1 has 18,439 vertices, 36,874 triangles and up to four active skin weights per vertex. The first native anatomy gate should use full-body poses and independently fitted head, eyes, hands, and feet.
