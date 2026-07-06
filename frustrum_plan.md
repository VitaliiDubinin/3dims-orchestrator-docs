API Contract — Camera Frustum Visibility Filtering for Prompt Generation
Confirmed scope: no new routes, no new Pydantic schemas. This wires visibility data through the existing generic project-save/generate-prompt pipeline.

Server side
No new endpoint. Two existing pieces change:

PATCH /project/user/{project_id} (user_project:change-project, project.py:456) — already accepts UserProjectUpdateReq.parameters: dict | None. No schema change needed; the UI will just include a new visible_ids: string[] key (uuids, matching each element's _hash) alongside sceneData/placingData/specs in that dict, same as every other shape's data does today.

POST /{project_id}/generate-prompt (project.py:340, service at project.py:540) — takes no body today, just reads parameters["placingData"] / ["specs"] / ["floor"] off the stored project. UserProjectService.generate_prompt gets a filtering step: read parameters.get("visible_ids"), and before calling fal_connector.generate_prompt(placing_data, specs, floor), drop entries from placing_data / specs["materials"] / specs["equipments"] whose element id isn't in visible_ids. If visible_ids is absent (older saved projects), fall back to unfiltered behavior — no breaking change.

Route signature/response model (str) is unchanged.

Gap found during research (needs to be closed as part of this feature, not a new endpoint but real work)
placingData (from preparePanels()) and specs.materials/specs.equipments (from prepareAdditionalMaterials()/prepareEquipments()) currently carry no element _hash/id — only sceneData does. For the backend filter step to mean anything, these two DTOs need an id field added on the UI side so each panel/material/equipment entry can be matched against visible_ids.

UI side (MobX + TanStack Query)
Computing visible_ids: in the scene layer (likely Builder.jsx/CameraManager.jsx), use Three.js Frustum.setFromProjectionMatrix(camera) + Box3/Sphere per-element bounds to test containment, producing an array of visible elements' _hash.
MobX: BuilderModule.prepareData() (BuilderModule.js:451) gains a visible_ids: this.computeVisibleIds() entry alongside sceneData/placingData/specs — same pattern as every existing field there, not a new store.
TanStack Query: unchanged mutation shape. useUpdateProject (useUpdateProjectMutation.jsx) already calls builderStore.prepareData() and PATCHes the whole parameters dict — visible_ids rides along for free once it's in prepareData()'s return value. The existing prompt-generation hook (useGenerateSketchesMutation/useGenerateSDImagesMutation) also needs no signature change — it just needs to fire after an update that included fresh visible_ids, so the two calls stay sequenced (save project → generate prompt), which is presumably already the existing flow.
Let me know if this matches your intent, or if you want visible_ids recomputed live at generate-prompt time (via a query param) instead of persisted — then I'll start on the branches (feat/frustrum in both repos, already pushed) once confirmed.