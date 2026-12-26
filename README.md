# Ansible Role: Cloudflare Tunnel

[![CI](https://github.com/nerdmeeting/cloudflare-tunnel/actions/workflows/ci.yml/badge.svg)](https://github.com/nerdmeeting/cloudflare-tunnel/actions/workflows/ci.yml)
[![Ansible Galaxy](https://img.shields.io/badge/Ansible%20Galaxy-nerdmeeting.cloudflare--tunnel-blue?logo=ansible)](https://galaxy.ansible.com/ui/standalone/roles/nerdmeeting/cloudflare-tunnel/)

Host your websites through a **free Cloudflare account** — no static IP and no open inbound
firewall ports required. This role connects your server to Cloudflare's global network over a
free [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/),
and your visitors automatically get HTTPS from Cloudflare's free edge certificates.
Because the tunnel is outbound-only, hosting from home means no router port forwarding:
your network stays closed to the internet, so there's no open doorway for attackers to
reach your server or reach your IoT devices and everything else on your home network.

Install and configure [`cloudflared`](https://github.com/cloudflare/cloudflared) to run a
named [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
as a systemd service. The role installs the `cloudflared` apt package, deploys the tunnel
credentials and a templated `config.yml`, and enables the service — so a host can serve
inbound web traffic through Cloudflare's edge **without a static IP or inbound port
forwarding**.

The default ingress routes Let's Encrypt **HTTP-01** challenges
(`/.well-known/acme-challenge/`) to the local HTTP server on port 80, then sends all other
traffic to the local HTTPS server on port 443 — so certificate issuance keeps working
through the tunnel.

## Requirements

- Ansible (ansible-core) **2.16+** on the controller.
- A target host running a supported Debian-family OS:
  - Ubuntu: focal, jammy, noble
  - Debian: bullseye, bookworm
- A Cloudflare Tunnel already created (you provide its UUID and credentials JSON).

## Role Variables

All variables are defined in [`defaults/main.yml`](defaults/main.yml).

| Variable | Default | Description |
|----------|---------|-------------|
| `cloudflare_tunnel_uuid` | `""` | **Required.** The Cloudflare Tunnel UUID (the tunnel's ID). |
| `cloudflare_tunnel_secret` | _unset_ | **Required, secret.** The tunnel credentials JSON object (`AccountTag`, `TunnelID`, `TunnelSecret`). Supply via **Ansible Vault**; never commit it. Written to `<config_dir>/<uuid>.json` with mode `0600` (`no_log`). |
| `cloudflare_tunnel_config_dir` | `/etc/cloudflared` | Directory holding `config.yml` and the `<uuid>.json` credentials file. |
| `cloudflare_tunnel_service_name` | `cloudflared` | Name of the systemd service the role manages. |
| `cloudflare_tunnel_unit_path` | `/etc/systemd/system/<service_name>.service` | Where the role writes its systemd unit. The cloudflared package ships no unit, so the role provides one (equivalent to `cloudflared service install`). |
| `cloudflare_tunnel_service_enabled` | `true` | Whether the service is enabled at boot. |
| `cloudflare_tunnel_service_state` | `started` | Runtime state (`started`, `stopped`, `restarted`; `restarted` restarts the service on every run, so it is not idempotent). Set to `stopped` when there is no live tunnel to connect (for example in CI). The restart handler only fires when this is `started`. |
| `cloudflare_tunnel_package` | `cloudflared` | APT package name. |
| `cloudflare_tunnel_apt_key_url` | `https://pkg.cloudflare.com/cloudflare-main.gpg` | URL of the cloudflared APT signing key (a dearmored keyring). |
| `cloudflare_tunnel_apt_keyring` | `/usr/share/keyrings/cloudflare-main.gpg` | Where the signing key is written and referenced via `signed-by`. |
| `cloudflare_tunnel_apt_repo` | `deb [signed-by=…] https://pkg.cloudflare.com/cloudflared any main` | The APT repository line. |
| `cloudflare_tunnel_ingress` | acme-challenge rule → `http://localhost:80`, then catch-all → `https://localhost:443` (`noTLSVerify: true`) | Ingress rules rendered into `config.yml`, evaluated top-to-bottom. **The final rule must be a catch-all** (no `hostname`/`path`). |

### Customizing ingress

Override `cloudflare_tunnel_ingress` to route your own hostnames. Keep a catch-all as the
last entry, and keep the acme-challenge rule first if you terminate Let's Encrypt on the
origin:

```yaml
cloudflare_tunnel_ingress:
  - path: /.well-known/acme-challenge/.*
    service: http://localhost:80
  - hostname: app.example.com
    service: http://localhost:3000
  - service: http_status:404   # catch-all (required, must be last)
```

## Example Playbook

Install the role:

```bash
ansible-galaxy role install nerdmeeting.cloudflare-tunnel
```

or via `requirements.yml`:

```yaml
roles:
  - name: nerdmeeting.cloudflare-tunnel
```

Use it (UUID and secret supplied from Ansible Vault):

```yaml
- hosts: web
  become: true
  roles:
    - role: nerdmeeting.cloudflare-tunnel
      vars:
        cloudflare_tunnel_uuid: "{{ vault_cloudflare_tunnel_uuid }}"
        cloudflare_tunnel_secret: "{{ vault_cloudflare_tunnel_secret }}"
```

## End-to-end setup: host your sites through the free tunnel

### [Roots Trellis](https://roots.io/trellis/) project

From zero to a site served through the tunnel — each step links to the official docs it
came from. The only requirement is Trellis, which provisions the server the role runs
on — Bedrock WordPress (single site or Multisite) and anything else that server hosts
ride the same tunnel. The steps were validated end-to-end against a real production
Trellis project (a WordPress Multisite), and assume a **macOS** control machine with
Trellis's Lima VM for development. Steps 1–2 (Cloudflare account, domains, tunnel) apply to any origin;
steps 3–7 are the Trellis wiring, and translate readily to any Ansible-managed nginx
server.

### 1. Create a free Cloudflare account and add your domain(s)

1. [Sign up for Cloudflare](https://dash.cloudflare.com/sign-up) on the **Free** plan (no
   payment method required).
2. Add each domain as its own zone: **Add a domain** → enter the domain → choose the
   **Free** plan.
3. If the domain uses DNSSEC,
   [turn it off at your registrar](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/#33-turn-off-dnssec)
   **before** changing nameservers, then wait a day for the old setting to expire from
   caches. Switching while it is still on can make the whole domain unreachable, mail
   included. `dig +short DS example.com` prints nothing once it is off; you can turn
   DNSSEC back on through Cloudflare after the zone is **Active**.
4. At your domain registrar, replace the domain's nameservers with the two Cloudflare
   assigns to that zone, then wait for the zone to show **Active** (minutes to a few
   hours).
5. Repeat for every domain you plan to serve.

**Condensed on purpose:** Cloudflare's own
[Add a site](https://developers.cloudflare.com/fundamentals/manage-domains/add-site/)
onboarding walks you through each screen — the list above is just the shape of it.
The one part that deserves your full attention: before switching nameservers,
**verify the imported DNS records against your old zone** — Cloudflare's automatic
scan is best-effort, and anything it missed (mail records like MX and SPF/DKIM TXT
entries, or less-used subdomains) breaks silently the moment the nameservers flip.
**A live site's web A/CNAME records must be correct before the switch too:** visitors
use them from the moment the nameservers change until the cut-over in step 7, so a wrong
one takes the site down. Only a domain with no live site can leave its web records until
step 7 — and even then, any mail or other services run on these records from day one.

**Set a live site's web records to DNS only (gray cloud) before the switch, and leave
them that way until step 7.** Cloudflare turns proxying on by default when you add a
domain, and a proxied record can show visitors certificate errors until the zone's edge
certificate is issued, which can take up to 24 hours.

**Privacy note:** each zone gets its own unshared
[Universal SSL](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/)
edge certificate covering only that domain (apex + first-level subdomains) — visitors'
browsers never see your other domains listed together on a certificate.

**Registrars:** any registrar works. Low-cost options with WHOIS privacy included:
[Porkbun](https://porkbun.com),
[Cloudflare Registrar](https://www.cloudflare.com/products/registrar/) (at-cost pricing;
domains must use Cloudflare nameservers — which this setup uses anyway),
[Namecheap](https://www.namecheap.com), and
[Squarespace Domains](https://domains.squarespace.com) (fine if your domains already live
there, but the others are cheaper).

### 2. Install cloudflared locally and create a tunnel (one per environment)

On your control node (the machine you run Ansible from):

```bash
brew install cloudflared     # macOS; other platforms: see Cloudflare's downloads page
cloudflared tunnel login     # opens a browser to authorize cloudflared for your account
cloudflared tunnel create my-site-development
```

`tunnel login` opens the Cloudflare dashboard listing **every domain on your account** —
select **any one** of them and click Authorize. One click authorizes your whole account
(you do not repeat this per domain): Cloudflare writes an account certificate to
`~/.cloudflared/cert.pem`, which is what lets `cloudflared` create, list, route, and
delete tunnels. The domain you picked only matters for the optional
`cloudflared tunnel route dns` shortcut below — dashboard CNAMEs work for every domain
regardless, and if the shortcut errors on a different zone, add the record in the
dashboard or re-run `cloudflared tunnel login` and select that zone.

`tunnel create` prints the new tunnel's **UUID** and writes its credentials to
`~/.cloudflared/<UUID>.json` — a mapping of `AccountTag`, `TunnelID`, and `TunnelSecret`.
**That file is the tunnel's secret.** Never commit it anywhere; it goes into Ansible
Vault in the next step.

**One tunnel per environment.** Connectors that share a tunnel's credentials
load-balance with each other, so reusing one tunnel across development, staging, and
production would silently split public traffic between machines. Create separate
tunnels (for example `my-site-development`, `my-site-staging`, `my-site-production`).

**Naming:** name tunnels after your **project and environment** — using your Trellis
environment names verbatim (`development`, `staging`, `production`, the same names as
your `group_vars/<environment>` directories) — not after domains: the tunnel belongs
to the server it runs on, and a single tunnel serves every domain hosted there. The
name is an account-private label (only the tunnel's UUID appears in public DNS). The
development tunnel is the first one you actually need: the smoke test in step 5 comes
before go-live in step 7.

**Do not create DNS records for a live domain yet.** The production tunnel is not
running until step 6, so a domain pointed at it now would go down with Cloudflare
error 1033. You create these records at the cut-over in step 7; they are described here
because they use the UUID you just created.

At the cut-over, each site host gets a **proxied CNAME** to `<UUID>.cfargotunnel.com`,
using its environment's tunnel — in the dashboard (zone → **DNS** → Add record, proxy
status **Proxied**) or from the CLI:

```bash
cloudflared tunnel route dns my-site-production example.com
```

In the dashboard the record looks like: **Type** `CNAME` · **Name** `@` (or the
subdomain) · **Target** `<UUID>.cfargotunnel.com` · **Proxy status** Proxied.

Nothing "turns on" until you create these records: building and running a tunnel
changes no DNS by itself, so a connected-but-unrouted tunnel is harmless. Each domain
starts riding the tunnel only when you point **its own record** at the tunnel's
target — and the UUID in that target is the entire selection mechanism. Every
tunnel's UUID is unique, so a record aimed at the production tunnel's UUID can only
route to the production tunnel, and records pointing anywhere else (a proxied A
record to your server, a CNAME to another hostname) never touch the tunnel at all.

### 3. Wire the role into Trellis

Add the role to `trellis/galaxy.yml` and install it:

```yaml
# galaxy.yml
- name: nerdmeeting.cloudflare-tunnel
```

```bash
trellis galaxy install
```

Add it to the `roles:` list of `dev.yml` and/or `server.yml`:

```yaml
- { role: nerdmeeting.cloudflare-tunnel, tags: [cloudflare-tunnel] }
```

Per environment, set the non-secret variables in `group_vars/<env>/main.yml`:

```yaml
cloudflare_tunnel_uuid: "<the tunnel UUID from step 2>"
cloudflare_tunnel_secret: "{{ vault_cloudflare_tunnel_secret }}"
cloudflare_tunnel_ingress:
  - service: https://localhost:443
    originRequest:
      noTLSVerify: true
      originServerName: example.com   # a hostname nginx serves — see below
```

Only if you keep Let's Encrypt at the origin (step 4 — discouraged behind the tunnel:
renewals become tunnel-dependent, and a multi-domain certificate publicly links your
domains in Certificate Transparency logs), add its challenge rule **above** the
catch-all:

```yaml
  - path: /.well-known/acme-challenge/.*
    service: http://localhost:80
```

`originServerName` matters more than it looks: cloudflared presents the ingress
service hostname — `localhost` — as the TLS server name, and Trellis's nginx default
server rejects handshakes for names it does not recognize (`ssl_reject_handshake`).
Without this line every request dies before HTTP even starts, surfacing as
Cloudflare 502 pages and `remote error: tls: unrecognized name` in
`journalctl -u cloudflared`. Set it to any hostname nginx serves (one of your
`site_hosts` canonicals); the per-request `Host` header still routes each domain to
the right site.

…and the secret in Vault (`ansible-vault edit group_vars/<env>/vault.yml`), copying the
values from `~/.cloudflared/<UUID>.json`:

```yaml
vault_cloudflare_tunnel_secret:
  AccountTag: "<from the JSON>"
  TunnelID: "<from the JSON>"
  TunnelSecret: "<from the JSON>"
```

### 4. Choose the origin SSL approach (Trellis `ssl.provider`)

Behind the tunnel there are three encrypted hops, and visitors only ever see the first:
browser ↔ Cloudflare edge uses the zone's Universal SSL certificate; edge ↔ your server
rides the tunnel's own credential-authenticated encrypted connection; and cloudflared ↔
nginx on localhost is covered by whatever certificate Trellis provisions. Your origin
certificate's only job is that last loopback hop, so all three Trellis providers work:

- **`self-signed`** — simplest behind a tunnel: free, no renewals, and nothing is
  published to public Certificate Transparency logs. Use the catch-all from step 3
  (`noTLSVerify: true` plus `originServerName`): the role's default catch-all does not
  set `originServerName`, so on its own it does not work with Trellis.
- **`manual` + a free [Cloudflare Origin CA certificate](https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/)**
  — up to 15-year validity; verify strictly by replacing `noTLSVerify` with
  `originRequest.caPool` pointing at the Origin CA root.
- **Keep `letsencrypt`** — works through the tunnel via the acme-challenge ingress rule
  in step 3, but renewals then depend on the tunnel being up, and a WordPress
  Multisite's certificate lists every mapped domain together in public CT logs.

If this server already serves sites with Let's Encrypt, decide here but do not change
`ssl.provider` yet — step 7 covers when to switch.

> **Do not enable** Trellis's `ssl.client_cert_url` (Cloudflare Authenticated Origin
> Pulls): cloudflared cannot present the client certificate, so nginx would reject all
> tunnel traffic.

### 5. Smoke-test on the Lima development VM

Use the dedicated development tunnel (created in step 2) in `group_vars/development`,
then:

```bash
trellis vm start
trellis provision --tags cloudflare-tunnel development
```

Verify with zero public exposure (no DNS records needed): the tunnel shows
**Healthy** in the Cloudflare dashboard (Networking → Tunnels), `trellis vm shell`
followed by `systemctl status cloudflared` shows the service active, and a second
provision run reports `changed=0`. Full site browsing through the tunnel is a
staging/production concern — dev's `.test` hostnames exist only in your local
`/etc/hosts`. Note the smoke test's limit: it proves the tunnel *connects*, but no
HTTP request traverses it until a real domain is routed in step 7 — which is why
the `originServerName` line from step 3 matters before you can see it fail.

### 6. Provision production and verify the tunnel (no DNS changes yet)

Create the production tunnel (step 2) and wire `group_vars/production` (step 3), then
(staging first, if you use one):

```bash
trellis provision --tags cloudflare-tunnel production
```

With no DNS records pointing at the tunnel, **this changes nothing about how your
sites are currently served** — it installs cloudflared alongside your existing hosting
and connects the tunnel. Verify it shows **Healthy** in the dashboard exactly as in
step 5.

### 7. Cut over DNS, one domain at a time

For each domain, first confirm that the zone's edge certificate is **Active** (SSL/TLS →
**Edge Certificates**), then replace its existing web A/CNAME records with the **proxied
CNAME** to `<production-UUID>.cfargotunnel.com` (step 2). Visitors move over as their
cached copy of the old record expires — about five minutes at Cloudflare's **Auto** TTL —
and reverting takes about as long if anything looks wrong.
Start with your lowest-stakes domain, confirm the site loads with the zone's
Cloudflare edge certificate, then migrate the rest. Once every domain rides the
tunnel and the old DNS records have expired from caches (wait out their TTL; a day is
usually enough), close the old inbound firewall ports / router forwards — the server no
longer needs them.

Verify from outside your own network. If you have ever pointed `/etc/hosts` at your
server for these domains (a common Trellis habit), your browser and `curl` will hit
the server directly and happily show a working site while proving nothing about the
tunnel — comment those lines out first, or test from another device on cellular.
`curl -sI https://example.com` should return the site with the zone's Cloudflare
edge certificate. On a domain with no live site, a proxied record aimed at an
unreachable origin returns a Cloudflare error (522/523) before the cut-over — a fine
baseline confirming the zone itself is live at the edge. On a live site, the same error
means visitors cannot reach it, so fix it right away.

Migrating an existing Trellis setup that already serves with Let's Encrypt? If you
chose a different provider in step 4, change it **last**:

1. **Cut the domains over with `ssl.provider: letsencrypt` still in place.** Until a
   domain's old DNS record expires from caches, some visitors still connect straight to
   your server, and a self-signed or Origin CA certificate would show them a browser
   warning. Returning visitors could not even click past it, because Trellis sends an
   HSTS header with Let's Encrypt. The step 3 ingress rule works with either
   certificate, so it needs no change here, and a renewal that falls due during the
   migration goes through it too.
2. **Switch the provider once every domain is on the tunnel** and the old records have
   expired. Run a full `trellis provision <environment>` for this: since
   [Trellis 1.35](https://github.com/roots/trellis/releases/tag/v1.35.0), provisioning
   with only `--tags wordpress` or `--tags nginx` after an SSL change can leave the
   nginx config invalid.

One leftover to clear by hand: once **no site** on the server uses Let's Encrypt,
remove `/etc/cron.d/letsencrypt-certificate-renewal` if it is there. Trellis 1.34 and
earlier renewed certificates from that cron job, and switching providers does not
remove it. Trellis 1.35 renews from nginx itself, but deletes the old cron job only
while at least one site still uses Let's Encrypt. A surviving job keeps checking for
renewals three times a month. On Trellis 1.34 and earlier those renewals can keep
succeeding through the tunnel, because nginx serves the ACME challenge path whatever
the SSL provider — and each success re-publishes a Multisite's full domain list to
Certificate Transparency logs.

One more leftover to clear when switching **to `self-signed`**: any files under
`/etc/nginx/ssl` whose names start with the site key (a previous `manual`-provider
era typically left `<site-key>.key` there). Trellis guards certificate generation
with `creates: "<site key>.*"`, so a single leftover match makes it silently skip
generating the certificate — and nginx then fails its config test over a
`<site-key>.cert` that was never written. Note that `/etc/nginx/ssl` is
root-only (`0700`), so list it and clear it from a root shell (`sudo -i`), not with
`sudo` one-liners whose globs expand as your login user.

### Caveats

- If you keep Let's Encrypt at the origin, renewals travel through the tunnel — leave
  `cloudflare_tunnel_service_state: started` on any host with auto-renewing
  certificates.
- The role's default `noTLSVerify: true` inverts cloudflared's documented default
  (`false`). On a loopback origin this trades certificate identity checks (which cannot
  succeed against `localhost` anyway) for zero-config encryption; upgrade to
  `originRequest.originServerName` (real certificate) or `originRequest.caPool`
  (Origin CA or your own CA) for strict verification.
- Do not point the catch-all at plain `http://localhost:80` when Trellis SSL is
  enabled — Trellis 301-redirects all non-ACME HTTP to HTTPS, so requests would bounce.
- Authenticated Origin Pulls are incompatible with the tunnel — see the warning in
  step 4.
- **fail2ban changes meaning behind the tunnel.** Web connections reach nginx from
  cloudflared on localhost, so fail2ban's firewall bans cannot block web attackers —
  their packets never hit your server's IP directly, and nginx jails become
  detection-only. Make sure nginx takes the real visitor IP from Cloudflare's
  `CF-Connecting-IP` header (real_ip) so logs stay meaningful, and keep fail2ban's
  default `ignoreip 127.0.0.1/8` so it never bans localhost and severs the tunnel
  path. The wiring is three directives in server context (for Trellis, a
  `trellis/nginx-includes/all/*.conf.j2` file) — note you trust **loopback**, where
  cloudflared connects from, not Cloudflare's published IP ranges as in direct-proxy
  setups, so direct requests are unaffected:

  ```nginx
  set_real_ip_from 127.0.0.1;
  set_real_ip_from ::1;
  real_ip_header CF-Connecting-IP;
  ```

  When checking the result, read `$remote_addr` (the rewritten visitor IP) —
  `$realip_remote_addr` intentionally keeps reporting the original loopback peer. To actually block offenders, ban at the edge instead: fail2ban's `cloudflare`
  action (Cloudflare API) or Cloudflare's native WAF / rate limiting. SSH jails are
  unaffected — SSH does not ride the tunnel.

## Testing

### Quick syntax check (no containers)

```bash
ansible-playbook -i tests/inventory tests/test.yml --syntax-check
```

### Molecule (Docker) end-to-end test

Spins up an Ubuntu container, applies the role with dummy credentials, checks idempotence,
and verifies the package, templated config (including the acme-challenge rule), secured
credentials, and enabled service.

```bash
python -m pip install --upgrade pip
pip install "ansible-core>=2.16" molecule molecule-plugins[docker] ansible-lint yamllint
molecule test
```

> Requires a running Docker daemon (Docker Desktop on macOS/Windows).

### Lint

```bash
yamllint .
ansible-lint
```

## Publishing

CI runs lint, syntax, and Molecule on every push and pull request
([`.github/workflows/ci.yml`](.github/workflows/ci.yml)). Pushing a bare semver tag
(`X.Y.Z`, e.g. `1.0.0`) triggers
[`.github/workflows/galaxy.yml`](.github/workflows/galaxy.yml), which runs
`ansible-galaxy role import` to publish the new version to
[Ansible Galaxy](https://galaxy.ansible.com/ui/standalone/roles/nerdmeeting/cloudflare-tunnel/)
(the published version is the tag; Galaxy strips a leading `v` if present). The workflow reads a
`GALAXY_API_KEY` repository secret (an API token from
<https://galaxy.ansible.com/ui/token/>).

## License

MIT

## Author Information

Role created by [Nerd Nathan](https://github.com/nerdmeeting) (`nerdmeeting`).
