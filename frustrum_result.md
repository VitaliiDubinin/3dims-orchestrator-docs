Done — implementation complete on both feat/frustrum branches
Server (server/backend/src/services/project.py, commit fe25729, pushed to backup):

Added _filter_by_visible_ids / _is_visible_entry helpers that recursively drop any dict carrying a _hash not present in visible_ids, leaving everything without a _hash untouched.
generate_prompt now reads parameters.get("visible_ids") and, if present, filters placing_data and specs before calling fal_connector.generate_prompt. Absent visible_ids → unfiltered (backward compatible with existing saved projects).
UI (ui/, commit 7f95eb9, pushed to backup):

Tagged every per-element DTO in prepareEquipments(), prepareAdditionalMaterials() (BuilderModule.js), and makeWallCuttingData's wallDto (CuttingUtils.js) with _hash — this was the gap flagged in the contract, since only sceneData carried it before.
New src/types/helpers/visibility.js — computeVisibleElementHashes({ camera, elements }) builds a THREE.Frustum from the camera's projection/view matrices and tests each element's bounding box.
New VisibilityBridge in MainScene.jsx, mirroring the existing ScreenshotBridge pattern: exposes an imperative sceneSettingsStore.visibilityQuery(elements) function bound to the live camera.
BuilderModule.prepareData() now calls that query and includes visible_ids in the payload alongside sceneData/placingData/specs — rides through the existing PATCH /project/user/{id} save, no new mutation needed.
Verification: field name (visible_ids) and identity key (_hash) match exactly on both sides; confirmed via grep against both commits. Empty-array edge case (nothing in frustum) currently falls back to unfiltered server-side, since Python treats [] as falsy — same code path as "absent." Flagging this as a judgment call rather than a bug: it means "camera facing away from everything" degrades gracefully to a full prompt rather than an empty one. Let me know if you'd rather it filter to nothing in that case instead.

Lint status update (2026-07-06): ran `npm install` in ui/ (737 packages, succeeded — Node 18.19.1 vs. some deps wanting >=20, non-blocking engine warnings, 23 known audit vulnerabilities unrelated to this change). `npm run lint` (`next lint`) fails before linting anything: `Cannot serialize key "parse" in "parser": Function values are not supported.` Confirmed this is a pre-existing eslint@9 / eslint-config-next@15.1.4 / FlatCompat bridge problem, not a finding against this diff — calling `eslint` directly on the 5 changed files bypasses the `next lint` wrapper but hits the same underlying flat-config issue (`File ignored because no matching configuration was supplied` on the 2 files it recognized; the other 3 weren't matched by any config at all). Treating as a known environment/tooling blocker per user decision; reviewed the diff manually instead. Fixing the eslint flat-config setup itself is out of scope for this task.

Frustum bounding-box fix (2026-07-06): checked `src/types/element3d.js` (the actual base class every buildable element extends — `Wall`, `Stove`, `Bench`, `Door`, `Window`, `Light`, etc. all `extends Element3d`) for the origin convention. Confirmed `(x, y, z)` (the computed getters, not the raw `_x/_y/_z` fields) is always the box's *center*: `get y()` returns `_y + height/2` (since `_y` is stored as the base), and `dimPosX`/`dimPosZ` subtract half of `width`/`length` from `x`/`z` to reach an edge — i.e. `x`/`z` are already centers. This matches `Element3d.build()`'s own `<mesh position={[x, y, z]}><boxGeometry args={[width, height, length]}>`, a centered box.

The real bug wasn't the origin — it was that the original `computeVisibleElementHashes` built its `Box3` with `setFromCenterAndSize(center, size)`, an axis-aligned box using raw `width`/`height`/`length`, completely ignoring `el.rotate`. For any element rotated ~90° about Y (walls, doors, windows running along Z instead of X — see `Element3d.dimX`/`dimZ`, which explicitly swap `width`/`length` for exactly this case), the frustum test box was built with the wrong footprint and would misjudge visibility.

Fixed in `ui/src/types/helpers/visibility.js`: replaced the manual `setFromCenterAndSize` call with a reusable unit-cube proxy `THREE.Mesh` (position = `el.x/y/z`, rotation = `el.rotate`, scale = `el.width/height/length`), then `box.setFromObject(proxyMesh)` to derive the true world-space AABB after rotation is applied — same approach `Element3d.build()` uses for the real rendered mesh, just without touching the scene graph.

Verification: `npm install` in ui/ succeeded (737 packages). `npm run build` succeeded (exit 0) — full production build completed, all 9 static/dynamic routes compiled, only the known pre-existing ESLint flat-config warning surfaced (non-blocking, build proceeded past it to "Collecting build traces" and finished normally).

Finalized: `feat/frustrum` merged into `dev_veresk` in both `ui/` and `server/`, pushed to `backup`.


Frustum feature is finalized. Summary:

Origin check — ui/src/types/element3d.js's Element3d is the actual base class (Wall, Stove, Bench, Door, Window, Light, etc. all extend it). Its computed x/y/z getters are always the box's center (confirmed via dimPosX/dimPosZ subtracting half-width/length, and y adding height/2 to the stored base _y).

Real bug found and fixed — not the origin, but rotation: the old setFromCenterAndSize built an axis-aligned box from raw width/height/length, ignoring el.rotate. Elements rotated ~90° (walls/doors/windows running along Z) got the wrong footprint. Fixed ui/src/types/helpers/visibility.js to use a reusable unit-cube proxy THREE.Mesh (positioned/rotated/scaled per element) + Box3().setFromObject(), which correctly derives the world-space AABB post-rotation.

Build — npm run build succeeded (exit 0), all 9 routes compiled; only the pre-existing, non-blocking ESLint flat-config warning surfaced.

Shipped — frustrum_result.md updated with full findings; feat/frustrum merged (--no-ff) into dev_veresk and pushed to backup in both repos:

ui/: 3ba5b3f..e9f3923
server/: 1bfc8a7..7d0e676
Note: feat/frustrum and dev_veresk still exist locally as separate branches (not deleted) — let me know if you want those cleaned up.

That task already completed and everything downstream of it is done — this looks like a stale wakeup firing after the work already finished. Quick recap of what happened:

Build result: npm run build (task buv0yyg1z) completed successfully — exit code 0, all 9 routes compiled, only the known non-blocking ESLint flat-config warning surfaced.

Everything on the todo list is complete:

✅ Checked element3d.js — confirmed (x,y,z) getters are box centers
✅ Fixed visibility.js to use Box3().setFromObject() for rotation-aware bounds
✅ npm run build succeeded
✅ frustrum_result.md updated with final findings
✅ Committed the fix (18d5869) on feat/frustrum in ui/
✅ Merged feat/frustrum → dev_veresk in both ui/ and server/
✅ Pushed dev_veresk to backup in both repos (ui/: 3ba5b3f..e9f3923, server/: 1bfc8a7..7d0e676)
Nothing left pending. Only open item is whether you want the now-merged feat/frustrum branches deleted (local and/or remote) — let me know if you'd like that cleanup.