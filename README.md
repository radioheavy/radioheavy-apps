# radioheavy Apps

A unified app catalog for Radioheavy projects.

This repository is the canonical `apps.json` feed for Radioheavy on [World Vibe Web](https://wvw.dev) and any other Appetit-compatible catalog. Instead of registering each app as a separate store, this repo publishes one store feed with multiple apps.

## Quick Links

- [apps.json](./apps.json)
- [radioheavy on GitHub](https://github.com/radioheavy)
- [World Vibe Web](https://wvw.dev)

## Included Apps

| App | Platform | Description | Links |
|------|------|------|------|
| **Captioneer** | macOS | On-device live captions, translation, and OBS-ready overlays for macOS | [Repo](https://github.com/radioheavy/captioneer) · [Latest Release](https://github.com/radioheavy/captioneer/releases/latest) |
| **Avalon** | Web | Visual prompt IDE for AI editing, reverse engineering, and image workflows | [Repo](https://github.com/radioheavy/avalon) · [Live Demo](https://avalon.oesnada.com) |
| **Wiro CLI** | CLI | Terminal client for discovering models, running tasks, and watching progress on Wiro AI | [Repo](https://github.com/radioheavy/wiro_cl-) · [Latest Release](https://github.com/radioheavy/wiro_cl-/releases/latest) |
| **Wiro Models Cleaner** | Chrome Extension | Chrome extension that filters and declutters the `wiro.ai/models` catalog | [Repo](https://github.com/radioheavy/wiro-extension) |

## Apps

### Captioneer

On-device live captions for macOS with real-time translation and OBS-friendly text output.

**Highlights**
- Local-first speech recognition
- Real-time translation into a target language
- Top, bottom, and floating caption overlays
- OBS text-file output for streaming workflows
- No account required for the core caption flow

**Links**
- [GitHub Repository](https://github.com/radioheavy/captioneer)
- [Latest Release](https://github.com/radioheavy/captioneer/releases/latest)

---

### Avalon

A privacy-first visual prompt IDE for image generation and AI workflows.

**Highlights**
- Visual tree editor for structured JSON prompts
- Natural-language AI editing for selected fields
- Prompt expansion and image reverse engineering
- Community prompt import flow
- Installable PWA experience

**Links**
- [GitHub Repository](https://github.com/radioheavy/avalon)
- [Live Demo](https://avalon.oesnada.com)

---

### Wiro CLI

A terminal client for discovering models, running tasks, and monitoring progress on Wiro AI.

**Highlights**
- Interactive first-run setup
- Model discovery and inspection
- Dynamic prompt input generation
- Live task progress updates
- Automatic output downloads
- Keychain-backed secret storage on macOS

**Links**
- [GitHub Repository](https://github.com/radioheavy/wiro_cl-)
- [Latest Release](https://github.com/radioheavy/wiro_cl-/releases/latest)

---

### Wiro Models Cleaner

A Manifest V3 Chrome extension for cleaning up the `wiro.ai/models` browsing experience.

**Highlights**
- Hide providers or model cards you do not want to see
- Filter by provider, keyword, or allowlist
- Persistent in-page control panel
- Route-aware filtering for SPA navigation
- Keyboard shortcut support for faster runs

**Links**
- [GitHub Repository](https://github.com/radioheavy/wiro-extension)

## How This Repo Works

This repository exists to publish one shared store feed for multiple Radioheavy apps.

- `apps.json` in the repo root is the source of truth
- World Vibe Web reads this repo as a single store
- Each app continues to live in its own dedicated repository
- Updating `apps.json` updates the catalog on the next WVW build cycle

## Adding or Updating an App

To add a new app to the Radioheavy catalog:

1. Open `apps.json`
2. Add a new app entry to the `apps` array
3. Make sure the app `id` is globally unique
4. Use categories supported by WVW
5. Commit and push the change

For updates, edit the existing app entry and push as usual.

## Schema

This catalog follows the World Vibe Web / Appetit schema:

- [`https://wvw.dev/apps.schema.json`](https://wvw.dev/apps.schema.json)

## Repository Structure

```text
.
├── apps.json
└── README.md
```

## Notes

- This repo contains catalog metadata, not the app source code
- App code, releases, assets, and licenses live in each app's own repository
- Screenshot and icon URLs in `apps.json` should remain publicly accessible

## License

This repository primarily contains store metadata.

Each listed app keeps its own license in its respective source repository.
