# Mint for Google Antigravity and Gemini CLI

Put 3D models in your project. Find one among Mint's more than 9,000 free CC0 models, have a simple object made to order for free, or use Mint Credits to have a custom GLB built from a description or photos.

## What to ask first

These work right after you install, before you sign in, and need no Mint Credits. Antigravity asks before it saves a file from mint.gg; choose **Allow**.

> Use Mint to find a free treasure chest and save the GLB in this project.

> Build a small Three.js scene with free models from Mint: a cabin, pine trees and a campfire.

> Use Mint to make a keychain with the name Emma, and save the STL for my 3D printer.

This one uses Mint Credits. It asks the assistant to tell you the cost and wait for your OK:

> Build a custom 3D model with Mint. Ask me what I want, tell me the cost and wait for my OK.

## What it costs

- **The free library:** nothing, and no account. The models are CC0, so you can use them in commercial projects with no attribution needed.
- **A simple object made to order:** nothing, and no account. You can use it in commercial projects. The objects come from ready patterns, not from AI.
- **A custom model:** Mint Credits from your account. A build at Low quality uses up to 2,000 Credits, and a build never uses more than the limit you set. [Credit packs](https://mint.gg/packs) start at $5 for 5,000 Credits, one time, without a subscription.
- **Your own models:** listing, viewing and downloading models you already made uses no Mint Credits.

## Install in Google Antigravity

**In the app:** open **Plugins > Marketplace**, find Mint and select **Add**. Antigravity opens your browser to sign in to Mint when the plugin connects. If Mint shows **Sign in required** under **Plugins > Installed**, sign in there.

**In Antigravity CLI:**

```sh
agy plugin install https://github.com/mintdotgg/mint-antigravity-plugin
```

Try a free model in chat first. If Mint is already connected, skip setup.

> Use Mint’s search_free_3d_models to find a pine tree. Give me a direct GLB link and its license. Use no Credits.

For your own assets or a paid build, sign in to Mint. In the CLI, open `/plugin`, select `mint` and choose **Sign in**. For a manually added server, open `/mcp`, select `mint`, press Enter and choose **Authenticate**.

Review the requested access in your browser. If you see an authorization code, paste it only into Antigravity’s sign-in field. Keep it out of chat and project files. Then return to chat and repeat your request. See [Connect Mint MCP to Gemini and Antigravity](https://docs.mint.gg/integrations/gemini) or the [Antigravity setup guide](https://mint.gg/guides/connect-mint-to-antigravity).

**No-account free MCP endpoints (no OAuth or Credits):** You can also add Mint's dedicated public endpoints directly in `.agents/mcp_config.json` or `agy mcp add --type http`:

- **Free CC0 3D Library (`https://mcp.mint.gg/mcp/library`):** search and preview 700+ human-made and scanned CC0 GLBs (`search_free_3d_models`, `show_free_3d_model`).
- **3D Print Maker (`https://mcp.mint.gg/mcp/print`):** build 222 kinds of millimeter STL and colored 3MF parts from plain words (`make_3d_print`, `list_3d_prints`; plain geometry, not AI).

## Install in Gemini CLI

```sh
gemini extensions install https://github.com/mintdotgg/mint-antigravity-plugin
```

Start a new Gemini CLI session and use `/mcp` to find the `mint` server. To connect your account, run `/mcp auth mint` and complete Mint sign-in. If you use Gemini in a browser or on a phone, follow the [Gemini web and mobile setup guide](https://mint.gg/guides/connect-mint-to-gemini).

## Build a custom model

Describe the object. For example:

> Use Mint to create a low-poly treasure chest as a 3D model. Check my available Credits and tell me the maximum Credits for Low quality. Wait for my approval before starting.

After you approve the budget, the assistant starts the build and checks its progress. A Low build usually takes 2 to 4 minutes, longer when Mint is busy. When it finishes, ask for the GLB. You can also ask for a change. That is a new build with its own cost, up to 2,000 Credits at Low, and the original is kept.

To build from a photo, give its public web address. For a photo on your computer, use [Image to 3D](https://mint.gg/image-to-3d) on the website.

## Check the connection

Ask your assistant to run Mint's `who_am_i` tool. It reports the connected account, and what you can do next if the account has no Mint Credits. To see work you already have, ask for your Mint projects or your most recent models.

The [3D Model Generation MCP Server](https://mint.gg/3d-mcp-server) page and [Mint MCP setup guide](https://docs.mint.gg/integrations/mcp) cover account authorization and supported clients.

## Related Mint 3D tools & docs

- **Browser AI 3D generation (Mint account + paid Credits; Low builds use up to 2,000 Credits; Credit Packs from $5):** [AI 3D Model Generator](https://mint.gg/ai-3d-model-generator) · [Image to 3D](https://mint.gg/image-to-3d) · [Text to 3D](https://mint.gg/text-to-3d) · [Credit Packs from $5](https://mint.gg/packs) · [Pricing & Credits](https://docs.mint.gg/guides/pricing-credits-and-packs)
- **Free local browser tools & CC0 3D models (no account):** [Online 3D Viewer](https://mint.gg/3d-viewer) · [GLB Editor](https://mint.gg/glb-editor) · [glTF validator](https://mint.gg/gltf-validator) · [Polygon Reducer](https://mint.gg/polygon-reducer) · [FBX Viewer](https://mint.gg/fbx-viewer) · [GLB to FBX](https://mint.gg/glb-to-fbx) · [glTF to FBX](https://mint.gg/gltf-to-fbx) · [OBJ to GLB](https://mint.gg/obj-to-glb) · [GLB to STL](https://mint.gg/glb-to-stl) · [STL Repair](https://mint.gg/stl-repair) · [Game-Ready Assets Checklist](https://mint.gg/game-ready-assets) · [Free CC0 3D models](https://mint.gg/free-3d-models?ref=github-antigravity-plugin) ([free GLB models](https://mint.gg/free-glb-models) · [free CC0 3D models](https://mint.gg/free-cc0-3d-models) · [Three.js](https://mint.gg/free-3d-models/for/three-js) · [Blender](https://mint.gg/free-3d-models/for/blender) · [STL](https://mint.gg/free-3d-models/format/stl) — GLB on every model page; direct FBX, OBJ+MTL, STL & USDZ on eligible Mint originals)
- **MCP, API, comparisons & prompts:** [3D MCP server](https://mint.gg/3d-mcp-server) · [3D model API](https://mint.gg/3d-model-api) (REST API; Mint account + paid Credits for AI generation) · [Gemini & Antigravity docs](https://docs.mint.gg/integrations/gemini) · [3D-only MCP (`/mcp/3d`)](https://docs.mint.gg/integrations/mcp) · [Best 3D Tools by Task](https://mint.gg/best-3d-tools) · [Best AI 3D Model Generator (Dec 2026)](https://mint.gg/best-ai-3d-model-generators) · [Meshy vs Tripo vs Rodin vs Hunyuan3D](https://mint.gg/compare/meshy-vs-tripo-vs-rodin-vs-hunyuan3d) · [AI 3D Prompt Library (1,800 prompts)](https://mint.gg/prompts) · [Text-to-3D Prompt Guide](https://mint.gg/guides/3d-model-prompt-guide) · [Tool reference](https://mcp.mint.gg/docs) · [Privacy](https://docs.mint.gg/privacy) · [Support](https://docs.mint.gg/support)
