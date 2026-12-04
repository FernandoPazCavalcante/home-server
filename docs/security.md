# Security checklist

Generic hardening for a home server running these stacks. None of it is specific to one network; adapt it to yours.

## Exposure

- **Prefer tunnels over port forwards.** Every public service here goes out through `cloudflared`, which only makes outbound connections. Nothing needs a port forward on the router.
- **Put an identity check in front of public apps.** App logins alone are a single wall. Cloudflare Access (Zero Trust → Access → Applications) adds an email one-time code or SSO before the request reaches the app. E-reader OPDS clients and other non-browser clients can't complete that login: add a bypass or service-token policy for those paths only.
- **Point tunnels at container names.** Configure a tunnel's public hostname as `http://<container>:<port>` (for example `http://calibre-web-automated:8083`), not the host IP. The app port then doesn't need to be published at all.
- **Docker-published ports bypass the host firewall.** Docker writes its own iptables rules, so `ufw deny` does not block a port listed under `ports:`. Use `PUBLISH_IP=127.0.0.1` in `.env` when you don't need the web UIs from other machines on the LAN.

## Router

- Change the router's admin password; turn off WPS and UPnP.
- Check that no port forward or DMZ points at a machine you didn't intend.
- Keep router and access point firmware up to date.
- Put smart-home devices (speakers, TVs, cameras, feeders) on a guest or separate network that can't reach your computers.

## Host

- SSH with keys only (`PasswordAuthentication no`), no root login.
- Turn on automatic security updates (`unattended-upgrades` on Debian/Ubuntu).
- Enable two-factor authentication on the accounts that control your infrastructure: Cloudflare, router vendor app, GitHub, domain registrar.
- Never commit `.env`; rotate a tunnel token from the Cloudflare dashboard if it leaks.

## Backups

- Keep three copies of what matters, on two kinds of media, one off-site. A second disk in the same box is not a backup.
- Use an encrypting tool (restic, Kopia, Borg) and test a restore now and then.
