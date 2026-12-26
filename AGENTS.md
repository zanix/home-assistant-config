# Home Assistant Configuration Guidelines

## Environment & Architecture
- **Host:** Standalone Home Assistant OS (HAOS) on an Intel mini-PC (`/config`).
- **Integrations:** Do not assume a fixed list here—see `README.md` for the full integration inventory and query `ha-mcp-server` for the active runtime setup.
- **NVR / Cameras:** Frigate 0.18 runs externally on an Unraid server with a PCIe Google Coral TPU and Intel Arc A380.
- **Local AI:** Ollama runs externally (`qwen3-vl:4b` for Assist and LLM Vision).

## Repository Documentation
- **Project Context:** Read `README.md` (relative to `/config`, or the repo root if working in a checkout) at the start of a session or before making structural edits to understand directory layout, naming conventions, custom integrations, and hardware/add-on notes.
- **Precedence & Drift:** Treat `README.md` as supplementary documentation, not a source of truth for live IDs or states. If `README.md` conflicts with `AGENTS.md` (especially Security & File Boundaries) or live `ha-mcp-server` output, follow `AGENTS.md` and verify against MCP.
- **Keep Edits Synced:** When adding or retiring packages, dashboards, or hardware integrations, note whether `README.md` needs a matching update—do not silently overwrite docs unless asked.

## MCP Tool Usage
- **Verify Before Writing:** Always use the `ha-mcp-server` MCP tools to verify exact `entity_id` names, device states, and available attributes before writing or editing automations, scripts, or templates.
- **No Guessing:** Never guess entity IDs. If an entity cannot be found via MCP, ask before inventing a placeholder.
- **Test Templates Live:** Validate complex Jinja2 templates against the live Home Assistant instance using the MCP template rendering tool before writing them into YAML.
- **Audit Dependencies:** Before modifying or deleting helpers, scripts, or entities, check for references across existing automations and dashboards via MCP.
- **Read-Only Default:** Treat MCP access as read-only unless explicitly asked to trigger a service, create/modify UI helpers, or test an action. Ask for explicit confirmation before calling state-changing services on critical infrastructure (e.g., UPS/power switches, networking equipment, security/locks, or climate controls).

## YAML & Automation Standards
- **Modern Syntax:** Always use modern Home Assistant automation syntax (`triggers:`, `conditions:`, `actions:`, singular `trigger:` / `action:` keys) rather than legacy `platform:` / `service:` syntax.
- **Targeting:** Prefer `entity_id:` over `device_id:` in triggers and actions so automations remain readable and survive device replacements.
- **Control Flow & Delays:** Prefer `choose:` blocks with clear `alias:` labels over deeply nested `if/then/else` blocks. Avoid long `delay:` actions that do not survive restarts; use `timer` helpers or `for:` state triggers instead.
- **Templates:** Use modern Jinja2 filters with explicit defaults (e.g., `| float(0)`, `| default('unknown')`) to prevent startup log errors when sensors are `unavailable`.
- **Modes & Safety:** Explicitly set `mode:` (`single`, `restart`, `queued`, or `parallel`) on every automation, and include cooldown conditions on camera/motion notifications to prevent alert spam.

## Dashboard & UI Guidelines
- When building or editing Lovelace dashboards, inspect existing views via MCP first to match the current layout and card style.
- Derive states dynamically rather than hardcoding values.

## Security & File Boundaries
- Never read, print, or modify `secrets.yaml`, `.vscode/mcp.json`, or anything inside `.storage/`.
- There is an example `secrets.yaml` file in the `.stubs` directory for reference, but do not expose or share its contents.
- Reference secrets strictly via `!secret <key_name>`.
- Before suggesting a configuration reload, remind me to run `ha core check` (or check Developer Tools > YAML) if editing `configuration.yaml` or included packages.
