# Live controls, starter cast, and photo fitting

Persona should feel responsive whether a person drags a slider, an OSC controller sends a pose, or an agent helps fit a face. The same character control should have the same name, range and output in each case. Keep the fitted character editable and bring its published revision into Polymour and Foreplay.

## One control system for Studio, OSC, and MCP

Define control metadata on the character schema. Each control has a stable name, type, unit, bounds, neutral value and the rig or material channels it drives. Expose measurements in artist units and expression or shape weights in named, documented ranges. An imported rig advertises the subset it can actually drive. Translate index-based legacy expression controls to names at the adapter boundary.

| Interface | Interaction | First acceptance test |
| --- | --- | --- |
| Studio | Direct viewport handles and sliders. Preview a drag continuously and commit it as one undoable action. Show the neutral value, latest value, and active expression or fit. | Edit jaw and eye direction, undo once, and see the original values in the scene and in the agent's inspection. |
| OSC | Use one input map for expressions, gaze, joints and look controls, with learnable assignments from a local controller. For example, `/persona/active/face/jaw_open` accepts a normalized float. Route packets through the platform adapter and bind locally by default. Resolve `active` to the selected character. | Drive gaze and expression together at 60–120 Hz. Coalesce updates per simulation tick and record receive-to-preview latency, dropped updates and frame time. |
| MCP | Discover controls, inspect the current project, propose an edit or fit, preview the diff, then commit by expected revision. Return normalized values, fit receipts and undo state. Keep long-running jobs separate from interactive edits. | Let an agent select a named face, preview a single edit and then a multi-control fit, commit it and undo it in Studio. A stale revision must return a conflict with the current revision. |

Use dirty updates in the rig solver and stage high-frequency input separately from committed project changes. Continuous OSC samples update the preview. A deliberate record or commit action makes an undoable edit or animation take. Foreplay's native XIPC transport can carry the same typed control updates on SexOS. macOS, Windows and Linux use their platform network adapters, and the web editor can receive the same controls through a local bridge or a browser-native input adapter. Provider credentials, paid submits, asset publication and destructive scene actions stay on their own explicit command paths.

## Original starter cast

Start with six original adult female and six original adult male identities on the same native rig family. Cover different facial structures and skin tones, plus a range of heights, builds and ages across the adult cast. Keep identities, body proportions, materials, grooms and wardrobe independent. A face should stay recognizable in neutral clay, without its hair, makeup or clothing. Offer neutral and expressive face poses, full-body pose studies, eye and mouth inspection, and two reference clothing sizes for each group. A realistic and a stylized presentation can share controls while retaining their distinct authored proportions.

Use Meta MHR for the first full-body basis. Build the library from original sculpts, licensed reference material, and catalogued MakeHuman/MPFB2 CC0 assets where a transfer adds value. Compare shoulder, pelvis, hands, feet, face silhouette and pose-dependent deformation for life drawing. Use authorized Humanoit and MetaHuman assets as references for quality, and keep the starter cast independently distributable. Measure neutral and posed silhouette error, landmark placement, eye and lip contact, garment clipping and GPU cost before calling a starter complete.

## Front and profile fitting

1. Load a front portrait and a profile, with a three-quarter view or scale reference when available. Let the artist align each camera and correct landmarks before fitting. Show the current model and reference at the same scale with optional translucent overlays and silhouettes.
2. Solve coarse neutral camera alignment and cranial proportions, then fit the jaw, nose, eye sockets, mouth and ear positioning with bounded native controls. Keep shape, expression, camera and illumination independent. Weight reliable landmarks more heavily and report regions the inputs barely observe.
3. Give the agent the available controls, landmarks, paired views, residuals and constraints through MCP. Let it request candidate fits against the same deterministic objective as the UI. Render each candidate in front, side and three-quarter clay before review. Commit the chosen parameters and any local correction as a revision with an exact undo.
4. Recheck eyelid closure, jaw motion, gaze, and silhouette in poses outside the reference images. Save landmark reprojection error and silhouette error per view. Photograph inputs remain local unless the user chooses an external provider workflow and supplies compatible source permissions.

## Tripo and Meshy as reference sources

Study generated human GLBs in neutral A/T pose. Record units and axes, mesh topology, textures and UVs, skin weights, supplied joint names, morphs if present, and any baked shadow or hair artifacts. Preserve the original GLB and provider terms. Compare against the same front/profile fit using paired landmarks, and record bidirectional RMS and P95 surface error. Import a suitable body rig as supplied for playback or fit its geometry to an editable Persona with topology and skinning intact. Transfer garments and accessory parts individually so a generated mesh can still be useful when its face or hands need revision. [Tripo rigging](https://developers.tripo3d.ai/en/docs/animations-rig) · [Meshy rigging](https://docs.meshy.ai/en/api/v2/rigging)
