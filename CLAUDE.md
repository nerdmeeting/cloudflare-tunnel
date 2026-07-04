# cloudflare-tunnel

An Ansible Galaxy role that installs and configures `cloudflared` to run a named Cloudflare
Tunnel, exposing internal services to the public through Cloudflare's edge without opening
inbound firewall ports. The role handles installing the `cloudflared` binary, templating the
tunnel configuration, registering the credentials, and managing the `cloudflared` service so
a host can serve one or more origins over an outbound-only tunnel.

> **Status:** standalone Ansible Galaxy role, published under the `nerdmeeting`
> namespace.

## Architecture

Classic standalone Ansible role layout at the repo root:

- `tasks/main.yml` — install the cloudflared apt key/repo + package, deploy credentials + `config.yml`, deploy the systemd unit, manage the `cloudflared` service.
- `defaults/main.yml` — all user-facing tunables (UUID, secret, config dir, service name/state, apt wiring, `cloudflare_tunnel_ingress`).
- `handlers/main.yml` — `Restart cloudflared` (guarded so it only fires when the service is meant to be running).
- `templates/config.yml.j2` — renders `tunnel`, `credentials-file`, and the ingress block from `cloudflare_tunnel_ingress`.
- `templates/cloudflared.service.j2` — the systemd unit that runs `cloudflared tunnel run` against the templated config (the cloudflared package ships only the binary, so the role provides the unit).
- `meta/main.yml` — Galaxy metadata (author, platforms, tags, license).
- `vars/main.yml` — internal constants (currently none required).
- `tests/` — `test.yml` + `inventory` for a localhost syntax check.
- `molecule/default/` — Docker converge + idempotence + verify scenario.

## Local dev

The role is consumed by Ansible, not run directly. The standard loop:

- `ansible-lint` — lint the role for best-practice and syntax issues.
- `yamllint .` — YAML style.
- `ansible-playbook -i tests/inventory tests/test.yml --syntax-check` — quick syntax check (no containers).
- `molecule test` — full create → converge → idempotence → verify → destroy cycle (needs Docker).

`ansible-galaxy` installs/publishes the role; `meta/main.yml` carries the Galaxy
metadata that makes it installable as `ansible-galaxy role install nerdmeeting.cloudflare-tunnel`.

## Env vars / secrets

The tunnel's identity is a **runtime secret** supplied to the role — never committed:

- **Tunnel credentials JSON** — the `<UUID>.json` content issued by `cloudflared tunnel create`,
  containing the tunnel secret. Supplied to the role as the `cloudflare_tunnel_secret` variable —
  a mapping with `AccountTag`, `TunnelID`, and `TunnelSecret` keys, typically Ansible
  Vault-encrypted; written to the managed host with restrictive permissions. This is the role's
  only credential path (token-based remotely-managed tunnels are out of scope).

Never echo, commit, or write a real credential value. `.gitignore` already excludes local
credential/vault artifacts.

## Contributing

This is a standalone, reusable role — the role documentation above is all an external consumer
needs. The maintainer's environment-specific workflow conventions (branching, issue tracking,
release process) live in an uncommitted `CLAUDE.local.md` and are intentionally kept out of the
public tree.
