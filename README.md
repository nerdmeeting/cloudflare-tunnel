# cloudflare-tunnel

Ansible role that installs and configures cloudflared to run a named Cloudflare Tunnel, exposing internal services to the public through Cloudflare's edge without opening inbound firewall ports.

## Requirements

Ansible 2.15 or newer. No external role dependencies.

## Role Variables

See `defaults/main.yml` for all tunables and their defaults.

## Example Playbook

```yaml
- hosts: all
  become: true
  roles:
    - role: nerdmeeting.cloudflare-tunnel
```

## License

MIT

## Author

Nerd Meeting Developers
