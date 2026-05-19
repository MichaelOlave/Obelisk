# Obelisk

Obelisk is an AI-powered Minecraft mod and modpack manager built around the CurseForge ecosystem. Its goal is to make modpack discovery, installation, updating, conflict detection, profile management, and troubleshooting dramatically easier by combining a clean manager UI with Hermes-driven orchestration and automation.

## Vision

Minecraft modding is still too fragmented and brittle. Players bounce between launchers, websites, ZIP files, version mismatch errors, and broken dependency chains. Obelisk aims to become the control tower for that workflow.

Instead of only being a downloader, Obelisk should act like an intelligent modpack operations layer:

- Discover and install modpacks through the CurseForge API
- Resolve dependencies and version compatibility issues
- Detect mod conflicts before launch
- Help users build and maintain custom profiles
- Use Hermes to orchestrate background tasks, recommendations, and remediation flows
- Provide a future path for server/client profile syncing and AI-assisted troubleshooting

## Core Idea

Obelisk combines three things:

1. **CurseForge API integration** for authoritative mod and modpack metadata
2. **Local modpack management** for installs, updates, profiles, and overrides
3. **Hermes AI orchestration** for smart automation, conflict analysis, guided fixes, and workflow coordination

## High-Level Feature Set

### Modpack Management
- Search CurseForge modpacks
- View pack details, supported versions, loaders, and dependencies
- Install modpacks into isolated profiles
- Update packs safely with changelog awareness
- Export and import profile manifests

### Mod Management
- Add/remove individual mods from a profile
- Detect required dependencies and optional companions
- Validate Minecraft version and loader compatibility
- Flag duplicate, deprecated, or incompatible mods

### AI-Powered Operations
- Hermes-guided troubleshooting for broken packs
- Conflict analysis based on crash logs and mod metadata
- Natural-language actions like:
  - "update this pack but keep performance mods pinned"
  - "find the mod causing the Fabric version conflict"
  - "build me a lightweight magic-focused 1.20.1 profile"
- Background orchestration for scans, updates, indexing, and repair suggestions

### Future Platform Features
- Client/server pack synchronization
- Shareable modpack blueprints
- Community recommendations and health scoring
- Automated backup and rollback points
- Plugin-like architecture for additional providers beyond CurseForge

## Proposed Architecture

```text
┌───────────────────────────┐
│      UI / Client App      │
│ desktop or web frontend   │
└─────────────┬─────────────┘
              │
┌─────────────▼─────────────┐
│      Obelisk Backend      │
│ profiles, installs, jobs  │
└───────┬─────────┬─────────┘
        │         │
        │         └──────────────────────┐
        │                                │
┌───────▼────────┐              ┌────────▼─────────┐
│ CurseForge API │              │ Hermes Orchestr. │
│ mods, packs,   │              │ AI workflows,    │
│ files, metadata│              │ diagnosis, tasks │
└────────────────┘              └──────────────────┘
```

## Suggested Initial Stack

This can change, but a practical starting point would be:

- **Frontend:** Next.js or Electron/Tauri-based desktop UI
- **Backend/API:** Node.js/TypeScript or Python
- **Local state/database:** SQLite
- **Job orchestration:** Hermes-driven task workflows
- **Minecraft metadata source:** CurseForge API
- **Package/profile storage:** local filesystem with manifest tracking

## Project Goals

### Short-Term
- Prove CurseForge search/install flows
- Stand up profile management basics
- Define a clean project architecture
- Establish how Hermes participates in orchestration versus direct app logic

### Mid-Term
- Add compatibility checks and repair workflows
- Build a usable UI for profiles, packs, and updates
- Add log parsing and AI-powered diagnostics

### Long-Term
- Become a dependable all-in-one Minecraft modpack command center
- Support intelligent automation beyond simple launcher behavior
- Expand to multi-provider and community workflows

## Repository Layout Proposal

```text
Obelisk/
├── README.md
├── docs/
│   └── roadmap.md
├── apps/
│   ├── desktop/
│   └── api/
├── packages/
│   ├── core/
│   ├── curseforge/
│   └── ai-orchestration/
└── data/
    └── profiles/
```

## Naming Rationale

**Obelisk** fits the idea of a central, durable control structure: a monolith that coordinates, anchors, and towers over a chaotic system. That matches the product concept pretty well.

## Next Steps

1. Decide whether Obelisk is desktop-first or web-first
2. Choose the primary implementation language and runtime
3. Define the CurseForge integration boundary
4. Design the Hermes orchestration role and task model
5. Build a minimal proof of concept for search + install + profile tracking
