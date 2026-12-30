---
name: mint-3d-models
description: Find a free ready-made 3D model (GLB), make a simple one to order at once, or have Mint build a custom one. Use when a game, website, Three.js, React Three Fiber, Babylon.js, Unity, Unreal, Godot, AR or 3D printing project needs a 3D model, prop, character, vehicle, plant, building or placeholder, or when the user asks about Mint, their Mint models or Mint Credits.
---

# 3D models from Mint

There are three ways to get a model. The first two are free and work before the user signs in to Mint. If the user has not asked for something custom, try the free library first.

## 1. A ready-made model from the free library

Mint's library has more than 9,000 CC0 models. Commercial projects may use them, and no attribution is needed. Searching it takes no sign-in and no Mint Credits.

1. Call `search_free_3d_models` once for each object. Put one or two plain English words for the object in `query`, not the style. Optional: `style` (`realistic`, `stylized` or `low-poly`), `max_triangles`, and `limit` (at most 12). If nothing matches, try a clear synonym with the same filters and check `lowPolyModels` or `freeAlternative` when present; ask the user before changing `style` or raising `max_triangles`. If Mint's tools are not there, fetch `https://mint.gg/free-3d-models/search.json?q=treasure+chest`, which answers the same way.
2. Read `match` in the answer. `named` means models carry those words in their name. `related` means these are the closest ones, and `hint` says how they were found. `none` means nothing matched; try one plain noun.
3. Each model has `slug`, `name`, `triangles`, `glbBytes`, `glbUrl`, `pageUrl` and `previewImageUrl`, plus `fbxUrl`, `objUrl` (a ZIP), `stlUrl` and `usdzUrl` where those files exist. If the request is clear, take the best match and say which one it is. If several would do, show up to three with their `pageUrl`, so the user can turn them in 3D and choose. `show_free_3d_model` opens one by its `slug` where the app can show it.
4. Save the file in the project under a `.glb` name, because most addresses do not end in one: `curl -fL --create-dirs -o public/models/treasure-chest.glb "<glbUrl>"`. Use your own copy, so the project keeps working offline and when a file moves. In Antigravity, sandboxed terminal commands have no network until the user allows the site. Allowing `mint.gg` also covers `cdn.mint.gg`.
5. Put it to work. In a web project, load it with `GLTFLoader` (Three.js) or `useGLTF` from `@react-three/drei` (React Three Fiber), add light, and frame the camera on its bounding box.
6. Set the size and the height yourself. In nearly every file the longest side is about 1.9 m, so a candy cane comes out as big as an oak tree. Scale each model to its real size. Most files have their origin in the middle, so then raise each one until the lowest point of its bounding box is at 0.

Library models are static: no rig and no animation. STL files are in millimeters and most open about 1,900 mm long, so scale them to the print size. `style=low-poly` is about the look; use `max_triangles` when the triangle count matters.

## 2. A simple object made to order

`make_simple_3d_model` makes one of 250 kinds of simple objects at once, in the size, colors and counts that the user wants and with a name on it: a keychain with the name Emma, a gear with 24 teeth, a box 80 x 60 x 40 mm, a phone stand, a red castle 20 cm tall. It takes no sign-in and no Credits.

1. Put one object in plain English into `request`: what it is, its size as a whole, counts, colors, a name. The measure of a part, such as the walls of a box, the hole of a gear or the cable in an organizer, goes into `settings` by the name that the answer lists for it.
2. The answer says what it understood and what it did not use, and has `glbUrl`, for most kinds also `stlUrl` and `threeMfUrl` for a 3D printer, the size in millimeters, and `settings` that you can change with a second call. Send every setting that is to stay changed again.
3. Save the files as in step 4 above. The GLB is in meters, so it already has its real size.

The objects come from ready patterns, not from AI. For people, animals and finished props use the library.

## 3. A custom model built by Mint

Mint Modeler builds a textured, static GLB from a description, from photos, or from both. It uses Mint Credits from the connected account.

1. Call `get_credits_balance`. Below 2,000 Credits, the price of a Low build, the answer has a `gettingStarted` block unless a payment is overdue. It says what the user can do now, what each way costs, and gives the links. Pass those on; an empty balance is not the end of the task. Mint's tools cannot buy Credits. The user does that on mint.gg.
2. Agree on the quality tier and a Credit limit before anything starts. Low is the default and uses up to 2,000 Credits. Medium uses up to 8,000 and High up to 25,000. Modeler suits objects, vehicles and buildings, not people, animals or other organic shapes. For those, offer a free library model, or an instant model (up to 500 Credits) that the user starts at https://mint.gg/chat?mode=instant.
3. Call `start_modeler_generation` with the description as `prompt`, the agreed `quality_tier`, a `max_credits` that covers the tier, and a new UUID as `request_id`. If the response is lost, send the same input with the same `request_id`; that does not start a second build.
4. For a photo with a public address, take a `project_id` from `list_projects` (or make one with `create_project`), call `upload_reference_image` with it and `source_url`, and pass the returned `referenceAssetId` in `reference_image_ids`. For a photo on the user's computer, https://mint.gg/image-to-3d is easier.
5. Poll `get_modeler_operation` with the `operation_id`, about every 10 seconds or as `pollIntervalMs` says. A Low build usually takes 2 to 4 minutes, longer when Mint is busy. Share `sessionUrl` so the user can watch. If you stop checking before it is done, say so.
6. When it has succeeded, call `get_asset_artifact_manifest` with `asset_type: "model"` and `asset_id` set to `resource.id`, then save the GLB from `downloadUrl` in the project.
7. A change is a new paid build at the same prices. After the user's OK, call `revise_modeler_model` with the `model_id`, the change as `prompt`, `quality_tier`, `max_credits` and a new `request_id`. The original is kept.

## Always

- Never start new paid work, repeat a failed build or raise the limit without the user's OK.
- Use only links that Mint returned. Do not guess model names, file addresses or measurements.
- Say so when nothing fits, instead of delivering a model of something else.
