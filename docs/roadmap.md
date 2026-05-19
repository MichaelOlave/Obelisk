# Obelisk Application Roadmap

## Product Direction

Obelisk should evolve in phases. The early goal is not to build the perfect launcher replacement immediately. The goal is to prove that AI-assisted modpack management can be reliable, useful, and faster than manual workflows.

---

## Phase 0 — Foundation and Product Definition

### Objectives
- Define product scope clearly
- Validate CurseForge API capabilities and limits
- Decide app shape: desktop-first, web-first, or hybrid
- Define Hermes' responsibility in the system

### Deliverables
- Product vision and success criteria
- Basic repository structure
- README and roadmap docs
- Initial architecture notes
- CurseForge API exploration notes

### Exit Criteria
- Clear MVP definition exists
- Core technical decisions are documented
- Foundational repo is ready for implementation

---

## Phase 1 — MVP: Modpack Discovery and Profile Installation

### Objectives
- Connect to CurseForge API
- Search and view modpacks
- Install a modpack into a local managed profile
- Store local profile metadata

### Deliverables
- CurseForge API client module
- Search results and modpack detail views
- Profile creation flow
- Local manifest storage for installed packs
- Basic install pipeline with progress reporting

### Exit Criteria
- A user can search for a pack and install it successfully
- Installed profile metadata can be reloaded locally
- Basic error handling exists for failed installs

---

## Phase 2 — Mod and Dependency Management

### Objectives
- Manage mods inside a profile
- Validate dependencies and compatibility
- Detect common breakage patterns before launch

### Deliverables
- Add/remove mod workflow
- Dependency resolution layer
- Minecraft version + mod loader compatibility checks
- Duplicate/incompatible mod warnings
- Profile validation screen or command

### Exit Criteria
- Users can modify a profile safely
- Common dependency errors are caught before runtime
- Compatibility logic is deterministic and explainable

---

## Phase 3 — Hermes AI Orchestration Layer

### Objectives
- Introduce AI-assisted workflows that provide real operational value
- Let Hermes coordinate background tasks, analysis, and troubleshooting
- Keep deterministic install logic separate from AI reasoning

### Deliverables
- Hermes orchestration service boundary
- Natural-language command layer for profile operations
- Conflict analysis workflow
- Crash/log parsing pipeline
- Suggested fix engine for broken packs

### Example AI Flows
- "Why did this pack stop launching after the last update?"
- "Which mod likely broke compatibility with NeoForge 1.20.1?"
- "Recommend performance mods for this Fabric profile."
- "Update this pack but preserve manually pinned mods."

### Exit Criteria
- Hermes can assist without owning critical deterministic logic
- AI suggestions are explainable and reviewable
- Troubleshooting saves measurable user time

---

## Phase 4 — UX Maturity and Reliability

### Objectives
- Improve usability, resilience, and trust
- Add recovery and rollback capabilities
- Make the product feel dependable instead of experimental

### Deliverables
- Better install/update progress UX
- Rollback snapshots or restore points
- Backup/export tools
- Rich error states and guided recovery
- Telemetry or local diagnostics for debugging

### Exit Criteria
- Failed operations are recoverable
- Users can undo dangerous changes
- Core workflows feel stable for daily use

---

## Phase 5 — Ecosystem and Expansion

### Objectives
- Expand beyond basic local management
- Enable collaborative and server-oriented workflows
- Open the architecture for future growth

### Deliverables
- Client/server profile sync
- Shareable modpack blueprints
- Community health indicators or recommendations
- Support for additional mod metadata providers if needed
- Plugin/extension architecture

### Exit Criteria
- Obelisk is more than a launcher helper
- Multi-user and multi-environment workflows are possible
- System is extensible without architectural rewrites

---

## Cross-Cutting Technical Priorities

These should be considered in every phase:

### 1. Deterministic Core Logic
Install, update, file operations, and validation logic should remain deterministic and testable. Hermes should orchestrate and assist, not replace critical core rules.

### 2. Auditability
Users should be able to see what changed, why it changed, and what Obelisk or Hermes recommended.

### 3. Rollback Safety
Modpack management breaks trust fast when actions are destructive. Reversibility matters.

### 4. Clear Domain Boundaries
Separate these concerns early:
- external metadata ingestion
- local profile state
- install/update execution
- AI orchestration
- UI presentation

### 5. Incremental Delivery
Avoid trying to build the whole empire at once. Obelisk should become useful in narrow slices first.

---

## Recommended Immediate Next Tasks

1. Choose product form factor: desktop app, web app, or hybrid
2. Choose implementation language and framework
3. Draft the domain model for:
   - modpack
   - mod file
   - profile
   - install job
   - compatibility issue
4. Prototype the CurseForge API integration
5. Define Hermes orchestration inputs/outputs and trust boundaries
6. Create the first technical implementation plan for MVP delivery
