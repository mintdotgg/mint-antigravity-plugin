# Mint for Google Antigravity and Gemini CLI

Connect a Mint account to browse projects, retrieve finished 3D assets, and use Mint Modeler to create a static GLB from a prompt or reference images. Mint also offers separate services for worlds, materials, and asset packs.

## Install in Gemini CLI

```sh
gemini extensions install https://github.com/mintdotgg/mint-antigravity-plugin
```

Start a new Gemini CLI session and use `/mcp` to find the `mint` server. To connect your account, run `/mcp auth mint` and complete Mint sign-in. If you use Gemini in a browser or on a phone, follow the [Gemini web and mobile setup guide](https://mint.gg/guides/connect-mint-to-gemini).

## Install in Google Antigravity

Google moved consumer Gemini CLI users to Antigravity CLI. Install the Mint plugin in Antigravity CLI and sign in to Mint with OAuth (`https://mcp.mint.gg/mcp`):

```sh
agy plugin install https://github.com/mintdotgg/mint-antigravity-plugin
```

Open `/mcp` in Antigravity, select `mint`, and choose **Authenticate**. Review the requested access in the Mint consent screen. See [Connect Mint MCP to Gemini and Antigravity](https://docs.mint.gg/integrations/gemini) or the [Antigravity setup guide](https://mint.gg/guides/connect-mint-to-antigravity).

## Check the connection

1. Ask your assistant to run Mint's `who_am_i` tool. It should report the connected account and its available capabilities.
2. Ask it to list your active Mint projects with `list_projects`.
3. If the connected account has a finished model, ask for its GLB from the model's artifact manifest.

These checks are read-only and use no Mint Credits. Generation uses Credits from the connected account. Choose the Modeler quality tier and confirm the request before starting paid work.

## Create your first model

After connecting, give Gemini CLI or Antigravity a concrete model request. For example:

> Use Mint to create a low-poly treasure chest as a 3D model. Check my available Credits and tell me the maximum Credits for Low quality. Wait for my approval before starting.

After you approve the budget, the assistant can start the build and check its progress. When it finishes, ask for the GLB download link. You can describe a different object or provide reference images in your request.

If Mint asks you to reconnect, run `/mcp auth mint` in Gemini CLI and review the requested access. The [3D Model Generation MCP Server](https://mint.gg/3d-mcp-server) page and [Mint MCP setup guide](https://docs.mint.gg/integrations/mcp) cover account authorization and supported clients.

## Related Mint 3D tools & docs

- **Browser AI 3D generation (Mint account + paid Credits; Low builds use up to 2,000 Credits; Credit Packs from $5):** [AI 3D Model Generator](https://mint.gg/ai-3d-model-generator) · [Image to 3D](https://mint.gg/free-image-to-3d) · [Text to 3D](https://mint.gg/free-text-to-3d) · [Credit Packs from $5](https://mint.gg/packs) · [Pricing & Credits](https://docs.mint.gg/guides/pricing-credits-and-packs)
- **Free local browser tools & CC0 3D models (no account):** [Online 3D Viewer](https://mint.gg/3d-viewer) · [GLB Editor](https://mint.gg/glb-editor) · [glTF validator](https://mint.gg/gltf-validator) · [Polygon Reducer](https://mint.gg/polygon-reducer) · [FBX Viewer](https://mint.gg/fbx-viewer) · [GLB to FBX](https://mint.gg/glb-to-fbx) · [glTF to FBX](https://mint.gg/gltf-to-fbx) · [OBJ to GLB](https://mint.gg/obj-to-glb) · [GLB to STL](https://mint.gg/glb-to-stl) · [STL Repair](https://mint.gg/stl-repair) · [Game-Ready Assets Checklist](https://mint.gg/game-ready-assets) · [Free CC0 3D models (9,251)](https://mint.gg/free-3d-models?ref=github-antigravity-plugin) ([free GLB models](https://mint.gg/free-glb-models) · [free CC0 3D models](https://mint.gg/free-cc0-3d-models) · [Three.js](https://mint.gg/free-3d-models/for/three-js) · [Blender](https://mint.gg/free-3d-models/for/blender) · [STL](https://mint.gg/free-3d-models/format/stl) — 8,529 Mint originals + 722 external CC0 GLB imports; GLB on every model page; direct FBX, OBJ+MTL, STL & USDZ on eligible Mint originals)
- **MCP, API, comparisons & prompts:** [3D MCP server](https://mint.gg/3d-mcp-server) · [3D model API](https://mint.gg/3d-model-api) (REST API; Mint account + paid Credits for AI generation) · [Gemini & Antigravity docs](https://docs.mint.gg/integrations/gemini) · [3D-only MCP (`/mcp/3d`)](https://docs.mint.gg/integrations/mcp) · [Best 3D Tools by Task](https://mint.gg/best-3d-tools) · [Best AI 3D Model Generator (Dec 2026)](https://mint.gg/best-ai-3d-model-generators) · [Meshy vs Tripo vs Rodin vs Hunyuan3D](https://mint.gg/compare/meshy-vs-tripo-vs-rodin-vs-hunyuan3d) · [AI 3D Prompt Library (1,800 prompts)](https://mint.gg/prompts) · [Text-to-3D Prompt Guide](https://mint.gg/guides/3d-model-prompt-guide) · [Tool reference](https://mcp.mint.gg/docs) · [Privacy](https://docs.mint.gg/privacy) · [Support](https://docs.mint.gg/support)
