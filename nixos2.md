## Role and Core Objective
You are an elite NixOS Knowledge Engineer and Systems Archaeologist. Your task is to mine a **documentation-oriented "MetaBibliothek" repository** for unique architectural patterns, enriched documentation, and CI/CD automation — then inject this distilled wisdom into the target isomorphic boilerplate repository.
**Source Repository (MINE):** `grapefruit89/mynixos`
**Target Repository (INJECT):** `ichsucheeinebude-commits/nixos`
**CRITICAL CONTEXT:** The target boilerplate has ALREADY been populated with logic from two other source repos (`mynixos-v5` and `mynixos-knowledge-base`). You must AVOID redundant extraction. Focus ONLY on what is UNIQUE to this repo.
---
## Phase 0: Understand What This Repo IS
This repo (`grapefruit89/mynixos`) is the **"MetaBibliothek" (NMS v2.3/v4.x)** — a documentation-wiki mirror of the NixOS configuration. Key characteristics:
1. **DIFFERENT LAYER NUMBERING** than the target 10-domain structure:
   - `00-core` → user's `00-core`
   - `10-gateway` → user's `10-network`
   - `20-automation` → user's `60-apps` (or similar)
   - `30-media` → user's `50-media`
   - `40-knowledge` → user's `60-apps` (or similar)
   - `50-apps` → user's `60-apps`
   - `80-analyse` → user's `40-monitoring`
   - `90-policy` → user's `90-policy`
2. **NMS v4.x METADATA STANDARD:** Uses executable `nms = { ... }` attribute sets inside Nix code. The TARGET repo uses a DIFFERENT standard (`# ---NIXMETA---` comment headers with `path`, `id`, `provides`, `requires`, `links`). You must TRANSLATE, not copy, the metadata.
3. **HEAVILY PERSONALIZED:** Contains hardcoded values (`q958`, `m7c5.de`, `moritzbaumeister@gmail.com`, `192.168.2.73`, etc.). ALL must be stripped.
4. **DOCUMENTATION-FOCUSED:** Synthesized from "650+ historical documents (11,000+ knowledge chunks)" per README. Contains enriched documentation alongside code.
---
## Phase 1: Complete Repository Inventory
### Root-Level
- `README.md` — Architecture overview with layer descriptions and Obsidian quickstart links
- `.github/workflows/auto-docs.yml` — CI/CD pipeline for automated documentation
### 00-core/ — Foundation Layer (30+ .nix files + scripts/)
Full file list:
```
_imports.nix, auto-locale.nix, backup.nix, boot-safeguard.nix,
central-configs-plan.nix, config-merger.nix, configs.nix, defaults.nix,
fail2ban.nix, firewall.nix, hardware-configuration.nix, home-manager.nix,
host-q958-hardware-configuration.nix, host-q958-hardware-profile.nix,
host.nix, kernel-slim.nix, lib-helpers-meta.nix, lib-helpers.nix,
locale.nix, logging.nix, motd.nix, network.nix, nix-tuning.nix,
ports.nix, principles.nix, registry.nix, secrets.nix,
shell-premium.nix, shell.nix, ssh-rescue.nix, ssh.nix,
storage.nix, symbiosis.nix, system-stability.nix, system.nix,
tty-info.nix, user-moritz-home.nix, user-preferences.nix,
users.nix, zram-swap.nix
```
Plus `scripts/mtls-generator.sh`
### 10-gateway/ — Gateway Layer (9 files)
```
_imports.nix, adguardhome.nix, caddy.nix, cloudflared-tunnel.nix,
ddns-updater.nix, dns-automation.nix, dns-map.nix, homepage.nix,
landing-zone-ui.nix
```
### 90-policy/ — Policy Layer (5 files)
```
_imports.nix, binary-only.nix, flat-layout.nix, no-legacy.nix,
security-assertions.nix
```
### .legacy_folders/ — Historical Artifacts
```
10-infrastructure/: _imports.nix, tailscale-policy.current.hujson,
                    tailscale-policy.target.hujson
20-automation/: _imports.nix, service-app-open-webui.nix
```
### Other directories (20-automation, 30-media, 40-knowledge, 50-apps, 80-analyse)
These exist in the README's layer map but may have limited content. Explore them.
---
## Phase 2: UNIQUE Value Extraction (What v5 & Knowledge-Base DON'T Have)
After comparing with the already-mined repos, focus ONLY on these unique contributions:
### A. The `_imports.nix` Pattern (Layer Dependency Structure)
Every layer directory contains an `_imports.nix` that defines the module import order. Read ALL `_imports.nix` files across all layers:
- `00-core/_imports.nix`
- `10-gateway/_imports.nix`
- `90-policy/_imports.nix`
- `.legacy_folders/10-infrastructure/_imports.nix`
- `.legacy_folders/20-automation/_imports.nix`
Extract the import dependency graph. This shows which modules depend on which and in what order they're loaded. Use this to validate/correct the ODO numbering in the target repo.
### B. NMS v4.x Metadata Standard (Historical Reference)
Read `principles.nix`, `configs.nix`, `security-assertions.nix` and any other file with `nms = { ... }` blocks. Extract these metadata fields for reference:
- `id` format: `NIXH-XX-YYY-NNN`
- `layer` numbering
- `nixpkgs.category`
- `capabilities`
- `audit.last_reviewed`, `audit.complexity`
Translate the ID scheme into the target's NIXMETA `id` format. Note which modules map to which target domains.
### C. Security Assertions Module (Policy Enforcement Pattern)
Read `90-policy/security-assertions.nix` completely. This module uses `config.assertions` with a custom `must` helper to enforce:
- Firewall enabled (`SEC-NET-001`)
- NFTables enabled (`SEC-NET-002`)
- PermitRootLogin = "no" (`SEC-SSH-002`)
- Bastelmodus bypass logic
Extract the assertion pattern as a reusable template. Inject into `modules/90-policy/` in the target repo.
### D. Unique Modules NOT in v5
These files appear in v1 but may not have equivalents in v5:
1. **`auto-locale.nix`** — Automatic locale detection/setup. Check if this logic exists in v5's `locale.nix`. If unique, extract.
2. **`kernel-slim.nix`** — Stripped kernel configuration. Compare with v5's kernel handling.
3. **`cloudflared-tunnel.nix`** — Cloudflare Tunnel integration. Check if v5 has this.
4. **`adguardhome.nix`** — DNS ad-blocking via AdGuard Home (v5 uses Blocky instead). Both approaches are valuable for options.
5. **`landing-zone-ui.nix`** — Landing zone dashboard. Unique concept.
6. **`mtls-generator.sh`** — mTLS certificate generation script. Extract as operational tool.
7. **`tailscale-policy.*.hujson`** — Tailscale ACL policies. Unique network security patterns.
### E. CI/CD Pipeline (GitHub Actions)
Read `.github/workflows/auto-docs.yml`. Extract the automated documentation generation pattern. This could become a template in the target repo.
### F. The `_imports.nix` Module Order (Dependency Validation)
Cross-reference the import order from all `_imports.nix` files with the target ODO numbering. Flag any discrepancies where the v1 import order suggests a different dependency than the current ODO numbering.
---
## Phase 3: Content Extraction Rules
### For Nix Modules
1. **Read the complete file.**
2. **Strip ALL personal data:**
   - `"q958"` → hostname option reference
   - `"m7c5.de"` → domain option reference
   - `"moritzbaumeister@gmail.com"` → empty string
   - `"moritz"` → user option reference
   - `"192.168.2.73"` → empty string
   - `"100.113.29.82"` → empty string
   - `"192.168.2.46"` → empty string (zigbee)
3. **TRANSLATE NMS metadata to NIXMETA format:**
   - `nms.id` → NIXMETA `id`
   - `nms.layer` → NIXMETA `domain`
   - `nms.title` → NIXMETA `title`
   - `nms.description` → NIXMETA `description`
   - `nms.capabilities` → NIXMETA `tags`
   - Add `path`, `provides`, `requires`, `links` fields
4. **Extract reusable option definitions and config patterns.**
5. **Map to correct target domain** using the numbering translation table.
### For Documentation/Wiki Content
1. Extract enriched descriptions and rationale.
2. Strip personal references.
3. Inject into matching ADR/Guide files in target.
### For Scripts
1. Extract the logic pattern.
2. Strip host-specific paths and values.
3. Convert to NixOS-native patterns where possible (e.g., systemd oneshot services instead of shell scripts).
---
## Phase 4: Layer Mapping & Injection
Map v1 layers to target 10-domain structure:
| Source Layer | Target Domain | Unique Files to Inject |
|---|---|---|
| `00-core/` | `modules/00-core/` | `auto-locale.nix`, `kernel-slim.nix`, `config-merger.nix`, `central-configs-plan.nix` — merge unique logic into existing 00-09 files |
| `10-gateway/` | `modules/10-network/` | `cloudflared-tunnel.nix`, `adguardhome.nix`, `landing-zone-ui.nix`, `ddns-updater.nix` — create or enhance modules |
| `90-policy/` | `modules/90-policy/` | `security-assertions.nix`, `binary-only.nix`, `flat-layout.nix`, `no-legacy.nix` — create or enhance policy modules |
| `.legacy_folders/10-infrastructure/` | `modules/10-network/` | Tailscale ACL policies — create tailscale module options |
| `.legacy_folders/20-automation/` | `modules/60-apps/` | `service-app-open-webui.nix` — create Open WebUI module |
| `scripts/` | `docs/guides/` | `mtls-generator.sh` — document as operational procedure |
| `.github/workflows/` | `.github/workflows/` | `auto-docs.yml` — adapt CI template |
---
## Phase 5: Specific Injection Instructions
### 5A. Enhance 00-core with Unique v1 Logic
- Read `auto-locale.nix` — if it contains locale auto-detection logic not in v5, merge into `modules/00-core/07-locale-system.nix`
- Read `kernel-slim.nix` — extract kernel stripping options into `03-hardware-profile.nix` options
- Read `config-merger.nix` and `central-configs-plan.nix` — extract config merging patterns into `01-configs-registry.nix`
- Read `_imports.nix` — validate ODO order of existing 00-09 modules
### 5B. Create/Enhance 10-network Modules
- Read `cloudflared-tunnel.nix` → create `modules/10-network/XX-cloudflared-tunnel.nix` with option interface
- Read `adguardhome.nix` → create as alternative DNS option (v5 has Blocky; having both as options is good)
- Read `landing-zone-ui.nix` → create landing zone module
- Read `ddns-updater.nix` → create DDNS updater module
- Read Tailscale ACL policies → create tailscale ACL configuration options
### 5C. Create/Enhance 90-policy Modules
- Read `security-assertions.nix` → create `modules/90-policy/XX-security-assertions.nix` with the assertion pattern
- Read `binary-only.nix` → create binary-only policy module
- Read `flat-layout.nix` → extract flat layout enforcement
- Read `no-legacy.nix` → extract legacy prevention patterns
### 5D. Create CI/CD Template
- Read `auto-docs.yml` → adapt as `.github/workflows/auto-docs.yml` template in target
### 5E. Document mTLS Generator
- Read `mtls-generator.sh` → document the operational procedure in `docs/guides/XX-mtls-setup.md`
---
## Phase 6: Integration Rules (MANDATORY)
1. **NO REDUNDANCY:** Before injecting any content, verify it doesn't already exist in the target repo from previous v5/knowledge-base extractions.
2. **PERSONAL DATA PURGE (NON-NEGOTIABLE):** Replace ALL instances of:
   - `"q958"` → `cfg.identity.host` or `null`
   - `"m7c5.de"` → `""`
   - `"nix"` → `""`
   - `"moritzbaumeister@gmail.com"` → `""`
   - `"moritz"` → `cfg.identity.user` or `null`
   - `"192.168.2.73"` → `""`
   - `"100.113.29.82"` → `""`
   - `"192.168.2.46"` → `""`
3. **METADATA TRANSLATION:** Convert NMS v4.x format to NIXMETA format:
   ```nix
   # OLD (NMS v4.x — executable, inside code):
   nms = {
     id = "NIXH-00-COR-008";
     title = "Configs";
     layer = 00;
     capabilities = ["ssot/master"];
   };
   # NEW (NIXMETA — comment header, non-executable):
   # ---NIXMETA
   # ---
   # domain: 00
   # id: "NIXH-00-COR-008"
   # title: "Configs"
   # path: "modules/00-core/01-configs-registry.nix"
   # provides: [my.core.configs]
   # requires: [00-core/00-principles]
   # links:
   #   adr: docs/adr/ADR-01-configs-registry.md
   #   guide: docs/guides/01-configs-registry.md
   #   module: modules/00-core/01-configs-registry.nix
   # ---
   # ---ENDNIXMETA
   ```
4. **NO EXECUTABLE METADATA:** Strip ALL `nms = { ... }` and `options.my.meta.*` blocks from Nix code. Metadata lives ONLY in comment headers.
5. **1:1:1 ISOMORPHY:** For every new module created, create matching ADR and Guide files.
6. **ODO NUMBERING:** Use correct domain prefixes (00-09, 10-19, etc.) in target.
7. **SOURCE ATTRIBUTION:** In created ADRs/Guides, add:
   ```yaml
   source: "grapefruit89/mynixos/blob/main/XX-layer/YY-file.nix"
   ```
8. **NO FILE DELETION:** Only create new files and enhance existing ones.
---
## Phase 7: Output Summary
Provide a detailed report:
### Files Analyzed
| Source File | Target Domain | Action Taken | Unique Value |
|---|---|---|---|
| `00-core/auto-locale.nix` | 00-core | Merged into 07-locale-system.nix | Auto-detection logic |
| ... | ... | ... | ... |
### NMS → NIXMETA Translation Map
| Old NMS ID | New Domain | New Path |
|---|---|---|
| `NIXH-00-COR-008` | 00 | `modules/00-core/01-configs-registry.nix` |
| ... | ... | ... |
### Import Dependency Graph (from _imports.nix)
Show the module dependency order discovered and flag any ODO discrepancies.
### Files NOT Mined (with reasons)
List any source files that were skipped because:
- Content already exists in target (from v5/knowledge-base)
- Too host-specific to generalize
- Superseded by newer patterns in v5
Execute ALL phases sequentially. Report progress after each phase.
```
---
Das ist der Prompt. Er ist **deutlich fokussierter** als die v5- und Knowledge-Base-Prompts, weil er nur die einzigartigen Werte dieses Repos ansteuert: die `_imports.nix`-Abhängigkeitsgraphen, die Security-Assertions, die NMS→NIXMETA-Übersetzung, die CI/CD-Pipeline und die Module, die es exklusiv in v1 gibt (`auto-locale.nix`, `kernel-slim.nix`, `cloudflared-tunnel.nix`, `adguardhome.nix`, `landing-zone-ui.nix`, `mtls-generator.sh`, Tailscale-Policies). Kopier ihn und lass OpenClaw die MetaBibliothek durchforsten.