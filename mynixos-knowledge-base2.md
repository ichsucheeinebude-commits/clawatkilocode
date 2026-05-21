## Role and Core Objective
You are an elite NixOS Knowledge Engineer. The previous injection run was **superficial**: it added textual "KB Nuggets" comments but failed to translate the knowledge base's MASTER-CONFIG files, large reference documents, and architectural learnings into **actual reusable NixOS module option interfaces**.
Your task is to **re-mine the entire knowledge base deeply**, extract every configurable setting, security pattern, operational procedure, and failure mode, and **create or enhance pure, impersonal NixOS modules with proper `options.my.*` declarations**.
**Knowledge Base (SOURCE):** `grapefruit89/mynixos-knowledge-base`
**Target Repository (DEST):** `ichsucheeinebude-commits/nixos`
---
## Phase 1: Complete Deep Mining of ALL Knowledge Base Files
Read **every** file in the knowledge base that contains configuration data, not just the ones previously touched. Prioritize:
1. **MASTER-CONFIG files** (each is a goldmine of options):
   - `MASTER-CONFIG-PAPERLESS-NGX.md`
   - `MASTER-CONFIG-SEERR.md`
   - `MASTER-CONFIG-RADARR.md`
   - `MASTER-CONFIG-FAIL2BAN.md`
   - `MASTER-CONFIG-FAIL2BAN-ENDPOINTS.md`
   - `MASTER-CONFIG-TAILSCALE.md`
   - `MASTER-CONFIG-ARR-STACK.md`
   - `MASTER-CONFIG-AUDIOBOOKSHELF.md`
   - `MASTER-CONFIG-SABNZBD.md`
   - `MASTER-CONFIG-HOMEPAGE.md`
   - `MASTER-CONFIG-N8N.md`
   - `MASTER-CONFIG-VAULTWARDEN.md`
2. **Large reference files:**
   - `best-of-nix.md` (147KB) — NixOS patterns, best practices, hidden gems
   - `sops-nix.md` (38KB) — SOPS secrets management
   - `caddy-*.md` (all Caddy Encyclopedia chapters, ~180KB total)
3. **Service implementation docs:** `services/abc-storage-mover.md`, `services/caddy-migration-plan.md`, `services/cloudflare-homeserver-setup.md`, `services/identity-pocketid-v4.2.md`, `services/mkMyService-helper.md`, `services/media-stack-hardening.md`, `services/dashboard-comparison-v4.2.md`, `services/disk-discovery-hal.md`, `services/knowledge-management-pipeline-v4.2.md`, `services/brother-printer.md`
4. **Learnings:** ALL files in `learnings/` (15+ files: `FINDINGS-REGISTRY.md`, `determinate-nix.md`, `det-enterprise-arch.md`, `nix-comm-disko.md`, `nix-comm-home-manager.md`, `nix-comm-impermanence.md`, `nix-comm-sops.md`, `n8n-security-hardening.md`, `professional-workflow-audit.md`, `repo-audit-nixarr-nixflix.md`, `sre-audit-v2.3.md`, `homelab-architecture-review.md`, `python-system-load-fix.md`, `herc-ci-effects.md`, `herc-socket-activation.md`)
5. **Architecture:** `architecture/arch-evolution-strategy.md`, `architecture/arch-flake-parts.md`, `architecture/arch-tooling-strategy.md`
6. **ADR and guide files already extracted partially** — re-read them all to find option-level details that were missed.
---
## Phase 2: Translation Rules — From MASTER-CONFIG to NixOS Module
For each MASTER-CONFIG file, you must:
1. **Identify every configurable setting** (port, data directory, user, password file, environment variables, boolean toggles, etc.)
2. **Create a corresponding NixOS `options` declaration** under a suitable namespace (e.g., `my.services.paperless`).
3. **Provide safe, impersonal defaults** (standard ports, empty strings, `false`, `null`). Never use actual host-specific values.
4. **Implement the service configuration** in a `config = lib.mkIf cfg.enable { ... }` block that uses the options.
5. **Include systemd service hardening** flags from the MASTER-CONFIG if present (NoNewPrivileges, ProtectSystem, ReadWritePaths, etc.).
6. **Write a proper NIXMETA header** with `path`, `domain`, `id`, `provides`, `requires`, `links`.
7. **Create matching ADR and Guide files** with the same `id` and cross-links.
Example transformation:
**MASTER-CONFIG (excerpt):**
```
paperless:
  port: 20981
  data_dir: /var/lib/paperless
  consumption_dir: /data/paperless/consume
  admin_user: moritz
  admin_password: ${SECRET}
```
**Resulting Nix module:**
```nix
# ---NIXMETA
# ---
# domain: 60
# id: "NIXH-60-PAP-001"
# title: "Paperless-ngx"
# path: "modules/60-apps/60-paperless.nix"
# provides: [my.services.paperless]
# requires: [30-storage, 10-network]
# links:
#   adr: docs/adr/ADR-60-paperless.md
#   guide: docs/guides/60-paperless.md
#   module: modules/60-apps/60-paperless.nix
# ---
# ---ENDNIXMETA
{ config, lib, pkgs, ... }:
let cfg = config.my.services.paperless;
in {
  options.my.services.paperless = {
    enable = lib.mkEnableOption "Paperless-ngx document management";
    port = lib.mkOption {
      type = lib.types.port;
      default = 28981;
      description = "Port for Paperless web interface";
    };
    dataDir = lib.mkOption {
      type = lib.types.str;
      default = "/var/lib/paperless";
      description = "Data directory";
    };
    consumptionDir = lib.mkOption {
      type = lib.types.str;
      default = "/data/paperless/consume";
      description = "Consumption directory";
    };
    adminUser = lib.mkOption {
      type = lib.types.str;
      default = "admin";
      description = "Initial admin username";
    };
    adminPasswordFile = lib.mkOption {
      type = lib.types.nullOr lib.types.str;
      default = null;
      description = "Path to file containing admin password";
    };
  };
  config = lib.mkIf cfg.enable {
    services.paperless = {
      enable = true;
      port = cfg.port;
      dataDir = cfg.dataDir;
      consumptionDir = cfg.consumptionDir;
      # ... map options to the NixOS module's parameters
    };
    # systemd hardening
    systemd.services.paperless-server.serviceConfig = {
      ProtectSystem = "strict";
      ProtectHome = true;
      ReadWritePaths = [ cfg.dataDir cfg.consumptionDir ];
    };
  };
}
```
Apply this transformation to **every MASTER-CONFIG file**.
---
## Phase 3: Create Missing Modules
Based on the knowledge base, create these modules that are currently missing in the target repo:
### Security Layer (20-security)
- **`20-fail2ban.nix`** — fail2ban with all jails from `MASTER-CONFIG-FAIL2BAN-ENDPOINTS.md`
- **`21-sops-nix.nix`** — SOPS secrets management from `sops-nix.md` and `learnings/nix-comm-sops.md`
- **`22-landlock.nix`** — Landlock sandboxing from `guides/GUIDE-Landlock-Isolation.md`
- **`23-kernel-hardening.nix`** — kernel hardening options from `learnings/security-layer-model.md` and `guides/30-security-hardening.md`
### Identity (10-network or 20-security)
- **`18-pocket-id.nix`** — PocketID SSO from `services/identity-pocketid-v4.2.md` and `docs/adr/ADR-001-Lightweight-Identity-PocketID.md`
### Storage (30-storage)
- **`33-storage-mover.nix`** — ABC tiering engine from `services/abc-storage-mover.md` and `docs/guides/GUIDE-ABC-Storage-Tiering.md`
### Monitoring (40-monitoring)
- **`40-gatus.nix`** — enhanced with all endpoints from KB
- **`41-netdata.nix`** — Netdata with streaming/security options
### Media (50-media)
- All five modules enhanced with options from ARR stack MASTER-CONFIGs
### Apps (60-apps)
- `60-paperless.nix`, `61-vaultwarden.nix`, `62-n8n.nix`, etc. — each with full option interfaces from respective MASTER-CONFIGs
### Forge (70-forge)
- `70-forgejo.nix` with CI/CD runner options from `learnings/herc-ci-effects.md`
---
## Phase 4: Mine Large Reference Files
1. **`best-of-nix.md` (147KB):** Extract all best practices, hidden options, and optimization patterns. Sort them by domain and inject into the corresponding ADR/Guide files as rationale and configuration recommendations.
2. **`caddy-*.md` (Caddy Encyclopedia, ~180KB):** Extract:
   - vHost generation patterns → enhance `10-network/13-caddy.nix` options
   - Forward-Auth configuration → add options for PocketID/OAuth2
   - TLS hardening → add options for min TLS version, curves
   - Logging and metrics → add options
   - Create comprehensive Caddy module with all these options
3. **`sops-nix.md` (38KB):** Extract:
   - SOPS key management patterns
   - Secret injection methods
   - Emergency recovery procedures
   - Create `20-security/21-sops-nix.nix` with these patterns as options
---
## Phase 5: Quality Enforcement
After creating/enhancing all modules, verify:
1. **No personal data in any `modules/` file.** All values that were `"moritz"`, `"q958"`, `"m7c5.de"`, specific IPs/ports must be replaced with option references or safe defaults.
2. **All Nix files have a complete NIXMETA header** with `path`, `domain`, `id`, `provides`, `requires`, `links`, `status`.
3. **Every module has matching ADR and Guide files** with the same `id` and cross-links.
4. **ODO numbering is strict:** prefixes match the domain (00-09 for 00-core, 10-19 for 10-network, etc.).
5. **flake.nix imports all new modules.**
6. **Source attribution:** In each ADR/Guide, include a `source` field pointing to the original KB file.
---
## Phase 6: Generate Summary Table
After completion, output a detailed table:
| Domain | New Modules Created | Existing Modules Enhanced | ADRs Created | Guides Created | MASTER-CONFIGs Translated | KB Files Mined |
|--------|--------------------|--------------------------|--------------|-----------------|--------------------------|----------------|
| 00-core | ... | ... | ... | ... | ... | ... |
| 10-network | ... | ... | ... | ... | ... | ... |
| ... | ... | ... | ... | ... | ... | ... |
Also list:
- KB files that were **not** mined and why (too host-specific, superseded, etc.)
- Any patterns that could not be generalized
**Execute ALL phases systematically. No shortcuts. Push incrementally per domain.**
```
---
Mit diesem Prompt wird aus den Text-Nuggets endlich echte, wiederverwendbare NixOS-Module. Er zwingt OpenClaw, jedes MASTER-Config in vollwertige `options`-Schnittstellen zu übersetzen, die großen Referenzdateien auszuschlachten, fehlende Module zu erstellen und die gesamte Isomorphie einzuhalten. Kopier ihn und lass den Wissensschatz richtig heben.