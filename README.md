# MaterialSlotBerth 1.0

[配布ZIPをダウンロード](./MaterialSlotBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Compact duplicate Blender material slots while preserving every object's shared-mesh material assignments and hidden overrides.**

A Mesh contains a material-slot array and per-polygon indices. Objects sharing that Mesh can each override slots at the OBJECT level. Merely comparing the Mesh's material names can accidentally merge two different object overrides. Blender can also retain an object's hidden material reference when its slot is currently linked to DATA; changing the link later can reveal it again. This offline, bounded tool compares all of these states before merging, minimizes remaining slot-index changes, and checks the saved candidate in Blender itself.

## Try it

Blender 4.3.2, background CLI and its embedded Python. No additional packages for the tool itself, no network, account or fees. Trusted, self-contained static .blend files only. Use the tested Blender version.

    blender --background --factory-startup --disable-autoexec --python-exit-code 1 --python material_slot.py -- inspect examples/override-trap/source.blend "Shared Panels" --output inspection.json
    blender --background --factory-startup --disable-autoexec --python-exit-code 1 --python material_slot.py -- repair examples/override-trap/source.blend examples/override-trap/plan.json my-result

Open my-result/candidate.blend in Blender. report.json includes the old→new map, groups, counts of changed face/active indices and native semantic hashes. Original input stays unchanged. Inspection JSON must be a new file. Repair output must be a new directory; a HOLD produces a report and nonzero exit, with no candidate for rejected repairs.

Use the plan_template object inside inspection.json as a separate JSON file. Example schema:

    {
      "source_sha256": "<from inspection>",
      "mesh": "Shared Panels",
      "separate": [],
      "pins": [[6, 0], [3, 3]]
    }

All indices are zero based, local Blender material slots. A pin [old slot, requested new slot] binds its whole equality group. Contradictory pins hold. To retain a particular identical slot as a separate identity, list its old index in separate; each listed slot stays separate. Unlisted identical slots may merge. Unique unused slots are retained by design. This is not unused-material deletion. If external tools depend on old slot numbers, use explicit constraints or do not run this compaction.

## Signatures and optimum

Each old slot's signature is its Mesh material datablock (local name or null), plus the ordered sequence of (DATA/OBJECT link mode, latent object material datablock or null) for **every actual object user** of the Mesh, including objects in a different scene or outside the current selection. A temporary RNA link toggle reads dormant OBJECT material and immediately restores the original mode. Objects with identical visible colors can still have different references or hidden overrides, so are not merged unless every signature field matches. This is identity, not approximate color equivalence.

Within the explicit separate policy, these signatures partition old slots into the minimum allowed equality groups. Among every feasible ordering of those groups, bitmask dynamic programming finds the one minimizing the number of polygon indices that change (secondary: minimize changed active material indices across users; tertiary: deterministic lexicographic group order). For group g assigned to output j, only faces with old index j belonging to g preserve their numeric index. The objective is therefore additive across assigned groups; the DP visits subset states and appends permitted groups. Pins constrain each group's location. The result is globally optimal **within this model**, not a general material/mesh optimizer.

Reconstruct the selected shared Mesh's slots, restore each user's link modes and latent material identities, update every polygon index and active material slot, then save to a temporary candidate and reopen via Blender. Other Mesh geometry and slot inventories must match. Native verified target inventory includes ordered topology, vertex coordinates/weights, supported generic attribute values including UV/color, custom corner normals when present, UV-layer state, users, basic object transforms/collections/vertex group names, material identities, latent link states, face indices and active slot mapping. Effective material identity for every face of every user is checked independently of the numeric slot index.

## Bounds and limitations

- Tested Linux Blender 4.3.2; no promise for other releases. Source must be a trusted local .blend (≤128 MiB). This is not a sanitizer or arbitrary-file security tool. Auto-execution disabled; no script execution from the source is requested.
- Static scene with mesh/camera/light/plain empty only. No external libraries, library overrides, scripts/text datablocks, sounds, movie clips, animation/actions, nonempty sequencer, compositor, constraints, modifiers, instances, shape keys or shared node groups. External image files rejected; packed/generated/viewer images allowed. No audio is generated. Material shader nodes are not rewritten; arbitrary shader appearance is not proved by the identity receipt.
- ≤256 objects, 128 meshes, 512 materials; ≤64 actual object users of each inspected Mesh; ≤64 old slots and ≤16 post-group slots for the selected Mesh. Per mesh ≤100k vertices and polygons, ≤400k loops, ≤64 attributes; aggregate geometry entries ≤500k, aggregate attribute entries ≤1.5m. Actual non-object mesh users are rejected. Unsupported RNA attribute fields hold.
- The material slots are reconstructed in-place on the same Mesh; the tool does not make each object single-user or alter topology. Unique materials and signatures are not deleted; Blender's ordinary save/reopen behavior applies to unrelated unused datablocks. No preservation claim for external numeric references, arbitrary custom properties that encode slot indices, unverified UI state, arbitrary material node behavior, GPU rendering, or complete .blend bytes. Reopen validates native state, not byte-identical .blend serialization.
- The goal is least disturbance to existing numeric slot indices under the chosen equality/pin policy. It does not minimize file bytes, draw calls, shader switches, or rendering time. To keep duplicate semantic categories separate, list them in separate.

## Measured verification

- Independent exhaustive oracle: 1,250 seeded cases; 934 feasible, 316 infeasible, 942 with pins, 683 with separation. All group partitions, layouts and tie-breaks match a separate brute-force permutation oracle.
- Blender 4.3.2 actual .blend save/reopen: six fixtures (override trap, pinned, explicit separation, identity, all equal, empty faces); 44→29 slots, 18 shared object users, 180 faces and 540 effective face/object assignments conserved, all 87 retained object-slot states checked, six other meshes unchanged. A user in another scene is covered. One dormant material has no fake user and no visible assignment, yet is retained across save/reopen.
- Real Cycles CPU render of override-trap: 192×192, all 36,864 decoded RGBA pixels identical; a deliberately unsafe Mesh-material-only merge changes five assignments and 817 pixels (maximum channel difference 199). Preview metadata removed. This is a synthetic render test, not universal shader equivalence.
- Actual built-in comparison, same override-trap: Remove Unused Slots 10→9, unique signatures 7→6, zero current effective face changes. Move Up 10→10 and seven signatures, zero face changes. MaterialSlotBerth 10→7 retaining all seven signatures. The built-in tools serve useful distinct cleanup/reorder purposes; the measured difference is the equality policy plus all-user/pinned least-change layout and readback.
- Ten holds: wrong hash, missing mesh, conflicting group pins, conflicting destination, invalid pin, duplicated separation, modifier, inert text datablock, shape key, empty speaker (no sound data).

Re-run tests from this folder using a new output path:

    python3 tests/test_oracle.py --output oracle-replay
    blender --background --factory-startup --disable-autoexec -t 2 --python-exit-code 1 --python tests/test_native.py -- --output native-replay
    blender --background --factory-startup --disable-autoexec -t 2 --python-exit-code 1 --python tests/test_baseline.py -- native-replay/override-trap/source.blend baseline-replay.json
    python3 tests/test_render.py native-replay/override-trap render-replay.json
    blender --background --factory-startup --disable-autoexec -t 2 --python-exit-code 1 --python tests/test_replay.py -- --output actual-example-replay

The PNG test uses Pillow (test only). Compare decoded pixels, not the metadata or timestamps in raw renderer output. Blender serialization can produce different candidate byte hashes on a fresh save; the shipped receipts hash the exact archived input and candidate files and the replay script compares all other report values and the independent reopened native inventories.

## Primary references and existing difference

- [Blender material assignment and DATA/OBJECT link mode](https://docs.blender.org/manual/en/latest/render/materials/assignment.html)
- [Blender MaterialSlot API](https://docs.blender.org/api/4.5/bpy.types.MaterialSlot.html)
- [Blender MeshPolygon material_index](https://docs.blender.org/api/3.6/bpy.types.MeshPolygon.html)
- [Blender object operators: remove unused / move material slot](https://docs.blender.org/api/current/bpy.ops.object.html)
- [Blender cleanup manual](https://docs.blender.org/manual/en/3.6/scene_layout/object/editing/cleanup.html)

These documented mechanisms and existing native operations make the handoff possible. The tool is an auditable, bounded workflow around them; no patent, novelty, market demand or all-tool superiority claim is made.

MIT. 日本語: README.ja.md.
