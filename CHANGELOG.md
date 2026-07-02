# Changelog

All notable changes to this role are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
role adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Published
versions are derived from bare semver git tags (`X.Y.Z`); Galaxy also strips a leading
`v` if present.

## [Unreleased]

## [1.0.0] - 2026-06-29

### Added

- Initial public release — standalone Ansible Galaxy role published as
  `nerdmeeting.cloudflare-tunnel`.
- Install `cloudflared` from the official Cloudflare APT repository (dearmored
  `signed-by` keyring).
- Deploy the tunnel credentials JSON (`0600`, `no_log`) and a templated `config.yml`.
- Run `cloudflared` as a managed systemd service, with `cloudflare_tunnel_service_enabled`
  / `cloudflare_tunnel_service_state` tunables and a restart handler guarded by the
  desired service state.
- Parameterized ingress (`cloudflare_tunnel_ingress`) whose default routes Let's Encrypt
  HTTP-01 challenges (`/.well-known/acme-challenge/` → `http://localhost:80`) before the
  `https://localhost:443` catch-all (`noTLSVerify: true`).
- Fully documented `defaults/main.yml` and a README with a variables table and example
  playbook.
- Molecule (Docker) scenario: converge, idempotence, and verify.
- GitHub Actions CI (yamllint, ansible-lint, syntax check, Molecule) and automated Ansible
  Galaxy import on version-tag push.

[Unreleased]: https://github.com/nerdmeeting/cloudflare-tunnel/compare/1.0.0...HEAD
[1.0.0]: https://github.com/nerdmeeting/cloudflare-tunnel/releases/tag/1.0.0
