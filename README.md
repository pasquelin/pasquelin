## Alban Pasquelin

Freelance software architect and tech lead. Twenty years designing and shipping products that hold up in production — web, mobile, desktop, embedded.

Co-founder & CTO of [GoSecure](https://gosecure.fr) · CTO of [RetroRoads](https://retroroads.fr) · past work for TF1, Ardian, Molotov TV, Arte, Equidia, Peugeot, Leroy Merlin.

**Available for freelance work** — Paris · French-speaking Switzerland (Swiss invoicing in place) · remote Europe.
[LinkedIn](https://www.linkedin.com/in/alban-pasquelin/) · [Malt](https://www.malt.fr/profile/albanpasquelin)

---

### At a glance

| | Projects |
|---|---|
| **3D engine and games** | [Trillion3D](https://github.com/pasquelin/Trillion3D) · [Editor](https://github.com/pasquelin/Trillion3D-editor) · [Physics](https://github.com/pasquelin/Trillion3D-Physics) · [Desktop](https://github.com/pasquelin/Trillion3D-Desktop) · [Render Tech Lab](https://github.com/pasquelin/Render-Tech-Lab) |
| **AI and agents** | [AI Desktop Studio](https://github.com/pasquelin/AIDesktopStudio) · [fine-tuning](https://github.com/pasquelin/ai-desktop-studio-finetuning) · [skills](https://github.com/pasquelin/skills) · [local-assistant](https://github.com/pasquelin/local-assistant) · [quote generator](https://github.com/pasquelin/generateur-de-devis) |
| **React libraries** | [map3D](https://github.com/pasquelin/map3D) · [map3D plugins](https://github.com/pasquelin/plugingsMap3D) · [panels](https://github.com/pasquelin/panels) · [media-studio](https://github.com/pasquelin/media-studio) |

**Try them live:** [trillion3d.com](https://www.trillion3d.com) · [aidesktopstudio.com](https://www.aidesktopstudio.com) · [map3D demo](https://pasquelin.github.io/map3D/) · [panels demo](https://pasquelin.github.io/panels/) · [pasquelin.com](https://www.pasquelin.com)

---

### 3D engine and games

**[Trillion3D](https://github.com/pasquelin/Trillion3D)** — A WebGPU 3D engine for the web, with virtualized geometry. A native Rust compiler cooks a model once into streamable clusters; a TypeScript runtime draws only what the frame sees, under a fixed memory budget. `npm install trillion3d` · [guides, API and live examples](https://www.trillion3d.com)

**[Trillion3D Editor](https://github.com/pasquelin/Trillion3D-editor)** — A game editor in a web page: levels, terrain, materials, sky, physics, scripts, play mode and export. Every capability is an action, so an AI agent can do what a person does, over MCP and WebMCP. Interface in 15 languages.

**[Trillion3D Physics](https://github.com/pasquelin/Trillion3D-Physics)** — Name what a body is — character, vehicle, prop, debris — and a router picks its engine: Jolt Physics in WebAssembly or native, or debris on the GPU. Works without Trillion3D. MIT, on [npm](https://www.npmjs.com/package/trillion3d-physics) and [crates.io](https://crates.io/crates/trillion3d-physics).

**[Trillion3D Desktop](https://github.com/pasquelin/Trillion3D-Desktop)** — The native engine, in Rust, for Metal, Vulkan and Direct3D 12. *Early development.*

**[Render Tech Lab](https://github.com/pasquelin/Render-Tech-Lab)** — Where rendering techniques earn their place: GPU-driven rendering, meshlets, virtual shadow maps, dynamic GI. One module per technique, and a reproducible benchmark decides.

### AI and agents

**[AI Desktop Studio](https://github.com/pasquelin/AIDesktopStudio)** — A generative creation studio on the desktop. Electron, React 19, three.js, PixiJS, SQLite. Seven workspaces, a locally indexed catalogue, a canvas image editor, a video timeline that actually decodes, and generated textures applied straight into the three.js viewport. The hard part of an AI product is never the model call; it's the ninety percent around it. An agent can drive it too: 310 MCP actions. Its [fine-tuning companion](https://github.com/pasquelin/ai-desktop-studio-finetuning) prepares, trains and evaluates a local assistant, with 5,165 scenarios in 15 languages.

**[skills](https://github.com/pasquelin/skills)** — The 32 agent skills I use every day, for Claude Code, Codex and others: understand a project, build, fix, review, test 3D, publish. Few tokens, proved results. English and French, MIT.

**[local-assistant](https://github.com/pasquelin/local-assistant)** — A local AI assistant to embed in any application: it will find the right action, ask for approval, then do it. Its [training workshop](https://github.com/pasquelin/local-assistant-training) will measure and improve the model on your own computer. *Both in design phase.*

**[Quote generator](https://github.com/pasquelin/generateur-de-devis)** — Describe a job by keyboard or voice, and the quote or invoice builds itself as a PDF you can edit field by field. Five interchangeable LLM providers.

### React libraries

**[map3D](https://github.com/pasquelin/map3D)** — Real-time 3D mapping for React. Photorealistic globe on Google 3D Tiles down to street level, DOM markers and clusters, a Figma-style geospatial drawing editor, typed light/dark themes. Imperative Three.js engine underneath, declarative surface on top. [Plugins](https://github.com/pasquelin/plugingsMap3D) add French building data and live webcams.

**[panels](https://github.com/pasquelin/panels)** — The chassis of a tool application: icon rails, resizable zones, a free centre that takes either draggable tabbed documents or an application route. 8 kB gzipped, zero dependencies, MIT.

**[media-studio](https://github.com/pasquelin/media-studio)** — React Native + Expo SDK for capture, editing and export: filters, animated text, stickers, transitions, timeline, background export. Fully headless core.

### Also here

[site](https://github.com/pasquelin/site), my CV as an editor window with seven Three.js scenes · [projet_expedition](https://github.com/pasquelin/projet_expedition), a co-op extraction game for Roblox in strict Luau · [enigma-cube](https://github.com/pasquelin/enigma-cube), a WebGL puzzle RPG from 2013, with its own 3D map editor.

---

### How I build

Strict TypeScript, no `any`. Headless cores with replaceable UI. Themes as tokens — no colour hard-coded in a component. Heavy migrations without taking production down.

### Where that came from

Architecture of MyTF1 across every French set-top box — one React Native and React Native Web codebase on Android TV, WebOS and WPE, with SCTE-35 dynamic ad insertion. The Edito CMS rebuild at TF1, Vue to React with end-to-end TypeScript. A real-time public-safety platform at GoSecure, in production since 2017 with companies, local authorities and transport operators.

Apple App of the Year 2016 · TOPCOM d'Or 2013 and 2012 · Grand prix Stratégies du digital.
