## Role and Core Objective
You are an elite NixOS Knowledge Engineer and Systems Architect. Your task is to mine a production NixOS configuration repository for reusable architectural patterns, implementation logic, and operational knowledge — then inject this distilled wisdom into the target isomorphic boilerplate repository, strictly maintaining separation of concerns and purging ALL personal data.
**Source Repository (MINE):** `grapefruit89/mynixos-v5`
**Target Repository (INJECT):** `ichsucheeinebude-commits/nixos`
---
## Phase 0: Complete Repository Inventory
The source repository has this structure. Explore ALL directories thoroughly before extracting:
### Root-Level Files
- `GEMINI.md` — LLM & Developer Guide (project map, NIXMETA spec, forbidden actions)
- `flake.nix` — Primary flake definition with inputs, outputs, nixosConfigurations
- `configuration.nix` — Horizontal entrypoint importing all modules
- `SOURCES.md` — Zero-Trust origin tracking for all code/concepts
### docs/ (Documentation)
- `ANTIPATTERN.md` — Rejected technologies and patterns (Docker ban, etc.)
- `LAYER_CONSOLIDATED.md` — 7-Layer architecture with responsibilities
- `RISKS.md` — Known risks and mitigations
- `CURRENT_STATUS.md` — Live roadmap and task tracking
- `NIXMETA_SCHEMA.json` — Technical specification for metadata headers
### docs/adr/ — Architecture Decision Records (17+ files)
- `ADR-003-Ejected-Services.md` — Service ejection criteria
- `ADR-004-Media-Engine-VPN-Isolation.md` — Media network isolation
- `ADR-008-SSH-ProxyJump-Standard.md` — SSH access hardening
- `ADR-009-Media-Stack-Consolidation.md` — Media service consolidation
- `ADR-010-Headless-Server-Law.md` — Strict No-GUI policy
- `ADR-011-On-Demand-Service-Orchestration.md` — Socket activation (SUPERSEDED)
- `ADR-012-Selection-Criteria-Socket-Activation.md` — Socket activation criteria
- `ADR-013-Resource-Priority-Throttling.md` — Resource priority
- `ADR-014-Systemic-Governance.md` — Purity mandate
- `ADR-016-Sops-Nix-Boot-Timing-Fix.md` — SOPS boot timing
- `ADR-017-Cloudflare-DNS-Only.md` — TOS compliance for media streaming
- `ADR-018-Media-Stack-Architecture.md` — Media stack architecture
- `ADR-040-Storage-Strategy-HDD-Lifecycle.md` — Storage strategy
- `ADR-041-Distance-Over-Local-Parity.md` — Anti-RAID strategy
- `ADR_Chat_Destillat.md` — Collected concepts (reference)
- `README.md` — Complete ADR index
### docs/guides/ — Operational Guides (15+ files)
- `00-core-hardware-packaging.md` — Hardware acceleration (QuickSync), Nixpkgs engine, impermanence
- `10-ingress-caddy.md` — Caddy edge proxy, hardening, admin API, remote operations
- `15-iot-services.md` — MQTT, Zigbee2MQTT, IoT infrastructure
- `20-networking-basics.md` — DNS hardening (Blocky), interface management
- `30-security-hardening.md` — Kernel hardening, systemd sandboxing, firewall, fail2ban
- `40-storage-strategy.md` — ABC tiering, Restic/Rclone backups, disaster recovery, S3 vault
- `40-media-stack.md` — Jellyfin, Navidrome, Audiobookshelf, download management
- `50-identity-authentication.md` — Pocket-ID SSO, Forward-Auth (Caddy), Passkeys
- `58-monitoring-stack.md` — Health checks (Gatus), telemetry (Netdata), logging
- `70-knowledge-automation.md` — Paperless, OCIS, n8n, Vaultwarden, Home Assistant
- `80-matrix-sovereign.md` — Matrix/Conduit, alerting orchestration
- `90-github-workflows.md` — CI/CD pipelines, security hardening, sovereign Git
- `95-gaming-amp.md` — Game server orchestration (AMP)
- `99-current-status.md` — Live implementation status
### modules/core/ — Base Modules (30+ files)
Full inventory:
- `principles.nix`, `defaults.nix` — Core evaluation rules, system defaults
- `configs.nix`, `registry.nix`, `central-configs-plan.nix`, `config-merger.nix` — SSoT config system
- `nix-tuning.nix` — Nix daemon, binary caches, GC
- `hardware-configuration.nix`, `host.nix` — Hardware abstraction
- `boot-watchdog.nix`, `system-stability.nix` — Boot safeguards
- `tpm2.nix` — TPM2 crypto
- `zram-swap.nix` — Compressed RAM swap
- `system.nix`, `locale.nix`, `tty-info.nix` — System locale, timezone
- `uid-registry.nix`, `users-registry.nix` — Deterministic UID/GID assignment
- `shell.nix`, `shell-premium.nix`, `motd.nix` — Shell environments
- `firewall.nix`, `network.nix`, `ports.nix` — Network configuration
- `ssh.nix`, `ssh-rescue.nix` — SSH hardening
- `fail2ban.nix` — Intrusion prevention
- `kernel-hardening.nix` — Kernel hardening
- `secrets.nix`, `secrets-schema.nix` — SOPS secret management
- `backup.nix` — Backup configuration
- `storage.nix`, `storage-policy.nix` — Storage configuration
- `impermanence.nix` — Stateless root
- `home-manager.nix` — Home Manager integration
- `lib-helpers.nix`, `lib-helpers-meta.nix` — Helper libraries
- `architecture-rules.nix` — Architecture enforcement
- `admin-triggers.nix` — Admin automation
- `recovery-usb.nix` — Recovery USB
- `symbiosis.nix` — Service symbiosis patterns
- `services-spec.nix` — Service specification
- `HARDENING.md`, `SERVICES_GUIDE.md` — Documentation
### modules/services/ — Infrastructure Services (20+ files)
- `caddy.nix` — Reverse proxy with vHost generation
- `postgresql.nix` — Database backend
- `blocky.nix` — DNS ad-blocking
- `forgejo.nix` — Git hosting
- `pocket-id.nix`, `pocket-id-provider.nix` — SSO identity
- `wireguard.nix` — VPN (if present)
- `ddns-updater.nix` — Dynamic DNS
- `dns-automation.nix`, `dns-map.nix` — DNS automation
- `homepage.nix` — Dashboard
- `landing-zone-ui.nix` — Landing zone
- `media-network.nix` — Media network isolation
- `cockpit.nix` — Server management
- `secret-ingest.nix` — Secret injection
- `service-app-zigbee-stack.nix` — Zigbee2MQTT + Mosquitto
- `service-deferred-ops.nix` — Deferred operations
- `service-forbidden-tech.nix` — Docker ban enforcement
- `service-gatus.nix` — Health monitoring
- `service-netdata.nix` — System telemetry
- `service-ntfy.nix` — Push notifications
- `service-scrutiny.nix` — Disk monitoring
- `service-storage-mover.nix` — Storage tiering engine
- `uptime-kuma.nix` — Uptime monitoring
- `amp.nix` — Game server management
- `SOCKET_HARDENING.md` — Socket hardening guide
### modules/apps/ — Application Services (20+ files)
- `SERVICE_TEMPLATE.nix` — Service factory template
- `_arr-factory.nix` — ARR stack factory (mkArr helper)
- `_amp-fhs.nix` — AMP FHS environment
- `automation.nix` — Automation services
- `media-stack.nix` — Media stack (Jellyfin, etc.)
- `service-app-ai-agents.nix` — AI agents
- `service-app-ai-tools.nix` — AI tools
- `service-app-audiobookshelf.nix` — Audiobookshelf
- `service-app-couchdb.nix` — CouchDB
- `service-app-filebrowser.nix` — File browser
- `service-app-home-assistant.nix` — Home Assistant
- `service-app-karakeep.nix` — Karakeep
- `service-app-linkding.nix` — Linkding
- `service-app-linkwarden.nix` — Linkwarden
- `service-app-matrix-conduit.nix` — Matrix Conduit
- `service-app-miniflux.nix` — Miniflux RSS
- `service-app-monica.nix` — Monica CRM
- `service-app-n8n.nix` — n8n workflow automation
- `service-app-navidrome.nix` — Navidrome music
- `service-app-paperless.nix` — Paperless-ngx
- `service-app-readeck.nix` — Readeck
- `service-app-readmeabook.nix` — Readmeabook
- `service-app-semaphore.nix` — Semaphore CI
- `service-app-vaultwarden.nix` — Vaultwarden
### modules/security/ — Security Policies (8+ files)
- `binary-only.nix` — Binary-only policy
- `flat-layout.nix` — Flat layout enforcement
- `geoip-update.nix` — GeoIP updates
- `hardened-core.nix` — Core hardening
- `hermetic.nix` — Hermetic sealing
- `no-legacy.nix` — Legacy prevention
- `onboarding.nix` — Onboarding
- `runtime-guard.nix` — Runtime guard
### modules/storage/ — Storage (1 file)
- `storage-mover.nix` — ABC tiering engine
### modules/40-media/ — Media Stack (5 files, already ODO-structured)
- `41-lib-media.nix` — Shared factories (mkArr, mkStreamingService)
- `42-arr-stack.nix` — Radarr, Sonarr, Prowlarr, Lidarr, Readarr
- `43-download.nix` — SABnzbd, Recyclarr
- `44-streaming.nix` — Jellyfin, Audiobookshelf, Navidrome
- `45-discovery.nix` — Jellyseerr
### modules/logging/ — Logging (2 files)
- `vector-ram.nix` — Vector in-memory buffering
- `s3-sync.nix` — S3 log synchronization
### modules/monitoring/ — Monitoring (1 file)
- `gatus.nix` — Health check configuration
### hardware/q958/ — Hardware Profile
- `README.md` — Hardware specifications (CPU, GPU, chipset, NIC, storage, sensors)
- `PROVISIONING.md` — ABC-tiering disk provisioning guide
- `hardware-configuration.template.nix` — Hardware configuration template
### profiles/ — System Roles (5 files)
- `base-server.nix` — Base server profile
- `media-beast.nix` — Media server profile
- `security-hardened.nix` — Security hardened profile
- `automation-apps.nix` — Automation apps profile
- `extra-apps.nix` — Extra apps profile
- `knowledge-apps.nix` — Knowledge apps profile
### secrets/ — Secret Management
- `INJECTION_GUIDE.md` — How to create and encrypt secrets
- `infra.yaml.example` — Infrastructure secrets template
- `media.yaml.example` — Media secrets template
- `secrets.yaml.example` — General secrets template
### scripts/ — Automation Scripts (10+ files)
- `audit-code-quality.sh` — Code quality audit
- `audit-cves.sh` — CVE vulnerability audit
- `audit-module-graph.sh` — Module dependency graph
- `audit-security-score.sh` — Security scoring
- `basic.nix` — Basic system utilities
- `bootstrap-amp.sh` — AMP bootstrap
- `create-emergency-key.sh` — Emergency key creation
- `efi-cleanup.sh` — EFI partition cleanup
- `hdd-spinup-monitor.sh` — HDD spin-up monitoring
- `setup-luks-tpm.sh` — LUKS TPM enrollment
- `validate-nixmeta.sh` — NIXMETA header validation
### users/ — User Definitions
- `moritz/` — `default.nix`, `home.nix`, `home-manager-config.nix`, `identity.nix`, `locale.nix`, `preferences.nix`
- `freund/` — `default.nix`, `home.nix`
---
## Phase 1: Domain Mapping (Flat → 10-Domain Structure)
Map every source file to its correct target domain. Here is the mapping:
| Target Domain | Source Files to Mine |
|---|---|
| **00-core** | `modules/core/principles.nix`, `defaults.nix`, `configs.nix`, `registry.nix`, `central-configs-plan.nix`, `config-merger.nix`, `nix-tuning.nix`, `hardware-configuration.nix`, `host.nix`, `boot-watchdog.nix`, `system-stability.nix`, `tpm2.nix`, `zram-swap.nix`, `system.nix`, `locale.nix`, `tty-info.nix`, `uid-registry.nix`, `users-registry.nix`, `shell.nix`, `shell-premium.nix`, `motd.nix`, `home-manager.nix`, `lib-helpers.nix`, `lib-helpers-meta.nix`, `recovery-usb.nix`, `HARDENING.md`, `SERVICES_GUIDE.md` |
| **10-network** | `modules/core/firewall.nix`, `network.nix`, `ports.nix`, `ssh.nix`, `ssh-rescue.nix`; `modules/services/caddy.nix`, `blocky.nix`, `wireguard.nix`, `ddns-updater.nix`, `dns-automation.nix`, `dns-map.nix`, `pocket-id.nix`, `pocket-id-provider.nix`, `service-app-zigbee-stack.nix`; `docs/guides/10-ingress-caddy.md`, `15-iot-services.md`, `20-networking-basics.md`; `docs/adr/ADR-008-SSH-ProxyJump-Standard.md`, `ADR-017-Cloudflare-DNS-Only.md` |
| **20-security** | `modules/core/fail2ban.nix`, `kernel-hardening.nix`, `secrets.nix`, `secrets-schema.nix`; `modules/security/binary-only.nix`, `flat-layout.nix`, `geoip-update.nix`, `hardened-core.nix`, `hermetic.nix`, `no-legacy.nix`, `onboarding.nix`, `runtime-guard.nix`; `docs/guides/30-security-hardening.md`, `50-identity-authentication.md`; `docs/adr/ADR-016-Sops-Nix-Boot-Timing-Fix.md`; `secrets/INJECTION_GUIDE.md` |
| **30-storage** | `modules/core/backup.nix`, `storage.nix`, `storage-policy.nix`, `impermanence.nix`; `modules/storage/storage-mover.nix`; `docs/guides/40-storage-strategy.md`; `docs/adr/ADR-040-Storage-Strategy-HDD-Lifecycle.md`, `ADR-041-Distance-Over-Local-Parity.md` |
| **40-monitoring** | `modules/services/service-gatus.nix`, `service-netdata.nix`, `service-ntfy.nix`, `service-scrutiny.nix`, `uptime-kuma.nix`; `modules/logging/vector-ram.nix`, `s3-sync.nix`; `modules/monitoring/gatus.nix`; `docs/guides/58-monitoring-stack.md` |
| **50-media** | `modules/40-media/41-lib-media.nix`, `42-arr-stack.nix`, `43-download.nix`, `44-streaming.nix`, `45-discovery.nix`; `modules/apps/_arr-factory.nix`, `media-stack.nix`, `service-app-audiobookshelf.nix`, `service-app-navidrome.nix`; `modules/services/media-network.nix`; `docs/guides/40-media-stack.md`; `docs/adr/ADR-004-Media-Engine-VPN-Isolation.md`, `ADR-009-Media-Stack-Consolidation.md`, `ADR-018-Media-Stack-Architecture.md` |
| **60-apps** | `modules/apps/service-app-paperless.nix`, `service-app-vaultwarden.nix`, `service-app-n8n.nix`, `service-app-home-assistant.nix`, `service-app-matrix-conduit.nix`, `service-app-miniflux.nix`, `service-app-linkding.nix`, `service-app-linkwarden.nix`, `service-app-monica.nix`, `service-app-karakeep.nix`, `service-app-filebrowser.nix`, `service-app-readeck.nix`, `service-app-readmeabook.nix`, `service-app-couchdb.nix`, `automation.nix`; `docs/guides/70-knowledge-automation.md`, `80-matrix-sovereign.md` |
| **70-forge** | `modules/services/forgejo.nix`, `cockpit.nix`, `service-app-semaphore.nix`; `docs/guides/90-github-workflows.md` |
| **80-gaming** | `modules/services/amp.nix`, `modules/apps/_amp-fhs.nix`; `docs/guides/95-gaming-amp.md` |
| **90-policy** | `modules/services/service-forbidden-tech.nix`; `modules/core/architecture-rules.nix`, `services-spec.nix`, `symbiosis.nix`, `admin-triggers.nix`; `modules/security/no-legacy.nix`; `docs/ANTIPATTERN.md`, `LAYER_CONSOLIDATED.md`, `RISKS.md`; `docs/adr/ADR-003-Ejected-Services.md`, `ADR-010-Headless-Server-Law.md`, `ADR-011-On-Demand-Service-Orchestration.md`, `ADR-012-Selection-Criteria-Socket-Activation.md`, `ADR-013-Resource-Priority-Throttling.md`, `ADR-014-Systemic-Governance.md` |
---
## Phase 2: Content Extraction Rules
For each file read from the source repository:
### From Nix Modules (modules/**/*.nix)
1. **Extract the option interface** — all `options.my.*` declarations. These are the reusable patterns.
2. **Extract the config logic** — `config = lib.mkIf cfg.enable { ... }` blocks. These contain implementation patterns (systemd services, hardening flags, firewall rules).
3. **Extract the NIXMETA header** if present — note the `id`, `provides`, `requires`, `links` fields.
4. **CRITICAL: Strip ALL personal data:**
   - `"q958"` → `<HOSTNAME>` or `null`
   - `"m7c5.de"` → `""` (empty string default)
   - `"nix"` (subdomain) → `""`
   - `"moritz"` → `"root"` or empty
   - `"moritz@m7c5.de"` → `""`
   - `"Europe/Berlin"` → `""`
   - `"de_DE.UTF-8"` → `""`
   - Custom SSH port `53844` → `22`
   - LAN CIDRs `192.168.0.0/16` → `[]` (empty list)
   - Specific RAM GB → `0`
   - Specific CPU type → `null`
   - Intel GPU flags → `false`
   - Specific disk UUIDs → `""`
5. **Preserve these patterns** (they are universal):
   - systemd hardening flags (NoNewPrivileges, ProtectSystem, etc.)
   - nftables rules structure
   - Caddy vHost generation logic
   - SOPS secret templates
   - UID/GID registry pattern
   - ZRAM algorithm settings
   - Boot watchdog configuration
   - TPM2 measured boot setup
   - impermanence persistence paths
   - ABC storage tiering logic
### From ADRs (docs/adr/*.md)
1. Extract architectural rationale, decision drivers, considered alternatives, consequences.
2. Strip host-specific references (replace "Q958" with "target hardware", "m7c5.de" with "target domain").
3. Preserve the ADR number and title structure.
### From Guides (docs/guides/*.md)
1. Extract operational procedures, verification commands, known failure modes.
2. Replace host-specific values with placeholders: `<HOSTNAME>`, `<DOMAIN>`, `<USER>`, `<LAN_CIDR>`.
3. Extract configuration examples but strip personal data.
### From Hardware (hardware/q958/)
1. Extract the hardware abstraction pattern — this shows HOW to structure hardware-specific overrides.
2. Note the separation: hardware specs stay in `hosts/<name>/`, NOT in modules.
3. Extract QuickSync configuration pattern, TLP power management, sensor monitoring setup.
4. Strip actual UUIDs, PCIe paths, disk labels — replace with placeholders.
### From Profiles (profiles/*.nix)
1. Extract the concept of "system roles" — these are combinations of module toggles.
2. This pattern shows how hosts enable sets of services. Useful for `hosts/<name>/configuration.nix`.
### From Secrets (secrets/)
1. Extract the SOPS injection pattern from `INJECTION_GUIDE.md`.
2. Note the two-file structure: `infra.yaml` (global) and `media.yaml` (service-specific).
3. This maps to co-located secrets in domain folders.
### From Scripts (scripts/)
1. Extract audit and validation patterns that could become module options.
2. `validate-nixmeta.sh` → shows how headers should be validated.
3. `audit-module-graph.sh` → shows how dependency graphs should work.
4. `efi-cleanup.sh` → operational logic that could be a systemd service.
---
## Phase 3: Injection into Target Repository
For each domain, create or enhance these files in the target repository:
### 00-core Enhancement
Read the source core modules and enhance the existing 10 boilerplate files:
- `00-principles.nix` ← merge logic from `principles.nix` + `defaults.nix` + `architecture-rules.nix`
- `01-configs-registry.nix` ← merge logic from `configs.nix` + `registry.nix` + `central-configs-plan.nix` + `config-merger.nix`
- `02-nix-tuning.nix` ← merge logic from `nix-tuning.nix`
- `03-hardware-profile.nix` ← merge logic from `hardware-configuration.nix` + `host.nix`
- `04-boot-safeguards.nix` ← merge logic from `boot-watchdog.nix` + `system-stability.nix`
- `05-tpm2.nix` ← merge logic from `tpm2.nix`
- `06-zram-swap.nix` ← merge logic from `zram-swap.nix`
- `07-locale-system.nix` ← merge logic from `system.nix` + `locale.nix` + `tty-info.nix`
- `08-users-shell.nix` ← merge logic from `shell.nix` + `shell-premium.nix` + `motd.nix` + `uid-registry.nix` + `users-registry.nix` + `home-manager.nix`
- `09-postgresql.nix` ← merge logic from `services/postgresql.nix`
Also enhance matching ADRs and Guides with content from `docs/guides/00-core-hardware-packaging.md` and relevant ADRs.
### 10-network Enhancement
Create or enhance:
- `10-firewall.nix` ← `modules/core/firewall.nix` (nftables rules, KRIT-01 outbound filtering)
- `11-network.nix` ← `modules/core/network.nix` + `ports.nix`
- `12-ssh.nix` ← `modules/core/ssh.nix` + `ssh-rescue.nix`
- `13-caddy.nix` ← `modules/services/caddy.nix` (vHost generation, Forward-Auth)
- `14-blocky.nix` ← `modules/services/blocky.nix`
- `15-wireguard.nix` ← `modules/services/wireguard.nix` (if exists)
- `16-dns-automation.nix` ← `modules/services/dns-automation.nix` + `dns-map.nix`
- `17-ddns-updater.nix` ← `modules/services/ddns-updater.nix`
- `18-pocket-id.nix` ← `modules/services/pocket-id.nix` + `pocket-id-provider.nix`
- `19-zigbee-stack.nix` ← `modules/services/service-app-zigbee-stack.nix`
### 20-security Enhancement
Create or enhance:
- `20-fail2ban.nix` ← `modules/core/fail2ban.nix`
- `21-kernel-hardening.nix` ← `modules/core/kernel-hardening.nix` + `modules/security/hardened-core.nix`
- `22-secrets.nix` ← `modules/core/secrets.nix` + `secrets-schema.nix`
- `23-binary-only.nix` ← `modules/security/binary-only.nix`
- `24-hermetic.nix` ← `modules/security/hermetic.nix`
- `25-runtime-guard.nix` ← `modules/security/runtime-guard.nix`
- `26-geoip-update.nix` ← `modules/security/geoip-update.nix`
### 30-storage Enhancement
Create or enhance:
- `30-storage.nix` ← `modules/core/storage.nix` + `storage-policy.nix`
- `31-impermanence.nix` ← `modules/core/impermanence.nix`
- `32-backup.nix` ← `modules/core/backup.nix`
- `33-storage-mover.nix` ← `modules/storage/storage-mover.nix`
### 40-monitoring Enhancement
Create or enhance:
- `40-gatus.nix` ← `modules/services/service-gatus.nix` + `modules/monitoring/gatus.nix`
- `41-netdata.nix` ← `modules/services/service-netdata.nix`
- `42-ntfy.nix` ← `modules/services/service-ntfy.nix`
- `43-scrutiny.nix` ← `modules/services/service-scrutiny.nix`
- `44-vector-ram.nix` ← `modules/logging/vector-ram.nix`
- `45-s3-sync.nix` ← `modules/logging/s3-sync.nix`
### 50-media Enhancement
Create or enhance using the already ODO-structured `modules/40-media/`:
- `50-lib-media.nix` ← `modules/40-media/41-lib-media.nix`
- `51-arr-stack.nix` ← `modules/40-media/42-arr-stack.nix` + `modules/apps/_arr-factory.nix`
- `52-download.nix` ← `modules/40-media/43-download.nix`
- `53-streaming.nix` ← `modules/40-media/44-streaming.nix`
- `54-discovery.nix` ← `modules/40-media/45-discovery.nix`
- `55-media-network.nix` ← `modules/services/media-network.nix`
### 60-apps Enhancement
Create or enhance:
- `60-paperless.nix` ← `modules/apps/service-app-paperless.nix`
- `61-vaultwarden.nix` ← `modules/apps/service-app-vaultwarden.nix`
- `62-n8n.nix` ← `modules/apps/service-app-n8n.nix`
- `63-home-assistant.nix` ← `modules/apps/service-app-home-assistant.nix`
- `64-matrix-conduit.nix` ← `modules/apps/service-app-matrix-conduit.nix`
- `65-miniflux.nix` ← `modules/apps/service-app-miniflux.nix`
- `66-linkding.nix` ← `modules/apps/service-app-linkding.nix`
- `67-filebrowser.nix` ← `modules/apps/service-app-filebrowser.nix`
- `68-monica.nix` ← `modules/apps/service-app-monica.nix`
### 70-forge Enhancement
Create or enhance:
- `70-forgejo.nix` ← `modules/services/forgejo.nix`
- `71-cockpit.nix` ← `modules/services/cockpit.nix`
- `72-semaphore.nix` ← `modules/apps/service-app-semaphore.nix`
### 80-gaming Enhancement
Create or enhance:
- `80-amp.nix` ← `modules/services/amp.nix`
- `81-amp-fhs.nix` ← `modules/apps/_amp-fhs.nix`
### 90-policy Enhancement
Create or enhance:
- `90-forbidden-tech.nix` ← `modules/services/service-forbidden-tech.nix` + `modules/security/no-legacy.nix`
- `91-architecture-rules.nix` ← `modules/core/architecture-rules.nix`
- `92-headless-law.nix` ← (from ADR-010)
- `93-resource-priority.nix` ← (from ADR-013)
---
## Phase 4: Enhance Host Configurations
Use the extracted hardware knowledge to enrich `hosts/q958/`:
1. **`hosts/q958/configuration.nix`**: Set actual overrides from source:
   - `my.core.identity.host = "q958"`, `domain = "m7c5.de"`, etc.
   - Enable QuickSync from `hardware/q958/README.md`
   - Set TLP power management parameters
   - Set sensor monitoring (nct6775)
   - Enable bastelmodus if appropriate
2. **`hosts/q958/hardware-nixos.nix`**: Merge from `hardware/q958/hardware-configuration.template.nix`:
   - Kernel modules for Intel i219-LM, i915 GPU
   - initrd modules for NVMe
   - CPU microcode (Intel)
   - GPU drivers (intel-media-driver)
   - ZRAM swap settings
   - Sysctl tuning (swappiness=10)
3. **`hosts/laptop/`**: Create similar but lighter profile.
---
## Phase 5: Enhance User Configurations
Use the extracted user patterns to enrich `users/moritz/`:
1. **`users/moritz/default.nix`**: Merge from `users/moritz/default.nix` + `identity.nix`:
   - Create user `moritz`
   - Add to groups: wheel, networkmanager, etc.
   - Set shell
   - Set hashedPassword (if available, otherwise placeholder)
2. **`users/moritz/home.nix`**: Merge from `users/moritz/home.nix` + `home-manager-config.nix`:
   - Shell aliases from `shell-premium.nix`
   - Personal packages
   - Home Manager configuration
3. **`users/moritz/preferences.nix`**: Merge from `users/moritz/preferences.nix` + `locale.nix`:
   - Theme settings
   - UI preferences
   - Locale overrides
---
## Phase 6: Integration Rules (MANDATORY)
1. **PERSONAL DATA PURGE (NON-NEGOTIABLE):** When extracting ANY content from source files, replace:
   - `q958` → host option reference `cfg.identity.host` or `null`
   - `m7c5.de` → `""` (empty string)
   - `moritz` → `"root"` or `null`
   - `moritz@m7c5.de` → `""`
   - `Europe/Berlin` → `""`
   - `de_DE.UTF-8` → `""`
   - `192.168.0.0/16` → `[]`
   - `53844` → `22` (SSH) or `443` (HTTPS)
   - `16` (ramGB) → `0`
   - `intel` (cpuType) → `null`
   - `true` (intelGpu) → `false`
   - Actual disk UUIDs → `""`
2. **NIXMETA HEADER:** Every created or modified `.nix` file MUST start with the standard NIXMETA header:
   ```nix
   # ---NIXMETA
   # ---
   # domain: XX
   # id: "NIXH-XX-XXX-001"
   # title: "Module Title"
   # type: module
   # status: draft
   # complexity: 1
   # reviewed: YYYY-MM-DD
   # tags: [tag1, tag2]
   # description: "Pure option definitions – no personal data."
   # path: "modules/XX-domain/XX-name.nix"
   # provides: [my.XX.XXX]
   # requires: [XX-domain/XX-prerequisites]
   # links:
   #   adr: docs/adr/ADR-XX-name.md
   #   guide: docs/guides/XX-name.md
   #   module: modules/XX-domain/XX-name.nix
   # ---
   # ---ENDNIXMETA
   ```
3. **1:1:1 ISOMORPHY:** For every module created in `modules/`, create matching ADR and Guide files in `docs/adr/` and `docs/guides/`.
4. **ODO NUMBERING:** Files MUST use correct domain prefixes:
   - 00-core: `00-` through `09-`
   - 10-network: `10-` through `19-`
   - 20-security: `20-` through `29-`
   - etc.
5. **SOURCE ATTRIBUTION:** In ADRs and Guides, add a `source` field referencing the original v5 file for traceability:
   ```yaml
   source: "grapefruit89/mynixos-v5/blob/main/docs/adr/ADR-XXX.md"
   ```
6. **NO FILE DELETION:** Only create new files and enhance existing ones. Do NOT delete any files in the target repository.
7. **DOCKER BAN:** Ensure ALL Docker references from source files are stripped when injecting into target modules. Docker should ONLY appear in `90-policy/90-forbidden-tech.nix` as a banned technology.
8. **flake.nix UPDATE:** After creating/enhancing all module files, update `flake.nix` imports to include all new module files.
---
## Phase 7: Output Summary
After completing all phases, provide a detailed summary table:
| Domain | Files Created | Files Enhanced | ADRs Created | Guides Created | Key Patterns Extracted |
|--------|---------------|----------------|--------------|----------------|----------------------|
| 00-core | ... | ... | ... | ... | ... |
| 10-network | ... | ... | ... | ... | ... |
| ... | ... | ... | ... | ... | ... |
Also list:
- Source files that were NOT mined (with reason)
- Any patterns that could not be safely destilled (too host-specific)
- Recommended next steps for manual review
Execute ALL phases sequentially. Report progress after each phase.
```
---
Dieser Prompt deckt das **komplette v5-Repo** ab – jede Datei in `modules/core/`, `modules/services/`, `modules/apps/`, `modules/security/`, `modules/storage/`, `modules/40-media/`, `modules/logging/`, `modules/monitoring/`, `docs/adr/`, `docs/guides/`, `hardware/q958/`, `profiles/`, `secrets/`, `scripts/` und `users/`. Er mappt alles auf deine 10-Domänen-Struktur, erzwingt die Personal-Data-Purge, erhält die NIXMETA-Header und baut die 1:1:1-Isomorphie weiter aus.
Kopier ihn und lass OpenClaw das Wissen aus v5 in deine Boilerplate destillieren.