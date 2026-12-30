# Network

No service is reachable from the internet by port forward. Public hostnames go
through Cloudflare tunnels with Cloudflare Access in front.

The router and VLAN details below were checked on calculon on 2026-12-29.

## Router: calculon (192.168.1.1)

- WAN is `re1`, on Verizon FiOS.
- All VLANs are tagged on `re0`. See [VLANs](#vlans).
- DHCP: ISC dhcpd on every VLAN except Cameras.
- DNS: Unbound listens on :53 and forwards to NextDNS over TLS. A domain that
  NextDNS blocks comes back as `SERVFAIL`; allow it in NextDNS, not in OPNsense.
  Local names live under `i.knowles.xyz`.
- IOT uses the router for DNS (`192.168.3.1`) since 2026-12-29. Before that,
  DHCP there gave out `8.8.8.8` first. A device with its own DNS server built in
  still bypasses the router.
- Keep "Use System Nameservers" off on Unbound's Query Forwarding page. It sends
  every lookup to Google in plain text, even though the NextDNS entries stay
  listed. To see what is really in use, run
  `unbound-control -c /var/unbound/unbound.conf list_forwards` on calculon.
- Admin access: `ssh root@192.168.1.1` with a key. See
  [Run commands on OPNsense](runbooks.md#run-commands-on-opnsense).
- Remaining WAN port forwards: UDP 45000–65535 to two Nintendo Switch consoles.
- calculon and wernstrom are both on Tailscale.

Plugins in use: `os-node_exporter`, `os-telegraf` (see
[Monitoring](monitoring.md)).

## VLANs

The main LAN is VLAN 10 (User). In every subnet the router is `.1`.

| VLAN | Name | Subnet | DHCP pool | Local domain | What's on it |
| --- | --- | --- | --- | --- | --- |
| 1 | Default | 192.168.0.0/24 | .100–.245 | `n.knowles.xyz` | Nothing seen on 2026-12-18 |
| 10 | User | 192.168.1.0/24 | .10–.254 | `i.knowles.xyz` | Computers, phones, wernstrom and all its guests except unifi |
| 20 | Cameras | 192.168.2.0/24 | Off | `c.knowles.xyz` | Security cameras recorded by Frigate |
| 30 | IOT | 192.168.3.0/24 | .6–.254 | `iot.knowles.xyz` | Smart plugs and switches, speakers, appliances, thermostat, generator monitor |
| 40 | Restricted | 192.168.4.0/24 | .100–.254 | `r.knowles.xyz` | Nothing seen on 2026-12-18. First appeared in the metrics on 2026-10-12 |
| 99 | Management | 192.168.9.0/24 | .100–.254 | `n.knowles.xyz` | UniFi controller, access points and switch |

OPNsense uses different names in different places:

| VLAN | Device | OPNsense interface |
| --- | --- | --- |
| 1 | `vlan001` | `lan` (not the main LAN, despite the name) |
| 10 | `vlan010` | `opt3` |
| 20 | `vlan020` | `opt2` |
| 30 | `vlan030` | `opt1` |
| 40 | `vlan040` | `opt5` |
| 99 | `vlan099` | `opt4` |

- **On wernstrom:** VLAN 10 arrives untagged, so a guest with no tag joins the
  main LAN. VM 100 unifi uses `tag=99`.
- **Cameras** need a fixed address, because DHCP is off there.
- **IPv6** is on for User and Restricted only.
- **Firewall rules** between VLANs are left out on purpose, because this
  repository is public.

## Public access

| Hostname | Path | Backend |
| --- | --- | --- |
| frigate.knowles.xyz | Cloudflare tunnel in CT 106 | Frigate |
| docker.knowles.xyz | Cloudflare tunnel in CT 106 | Portainer |
| grafana.knowles.xyz | Cloudflare tunnel in CT 106 | Grafana, 192.168.1.240:3000 |
| proxmox.knowles.xyz | Cloudflare tunnel in CT 106 | wernstrom :8006 |
| casa.knowles.xyz | Cloudflare tunnel in the Cloudflared app on haos | [Home Assistant](home-assistant.md) |
| genmon.knowles.xyz | Cloudflare tunnel in CT 106 | generator monitor flexo, 192.168.1.6:443 |

The CT 106 tunnel runs as the `cloudflare-tunnel` container with host
networking and a token. Every public host requires a Cloudflare Access login.

To add a hostname, add the Access application first and the tunnel route second,
so it is never public without a login. If it then fails with
`DNS_PROBE_FINISHED_NXDOMAIN`, the router or browser cached an earlier "no such
address" answer. The router can hold one for up to 30 minutes.

## Internal reverse proxy

Nginx Proxy Manager runs in CT 106 (192.168.1.4, admin UI on :81).

| Hostname | Backend |
| --- | --- |
| casa.knowles.xyz, homeassistant.i.knowles.xyz | Home Assistant 192.168.1.11:8123 |
| proxmox.knowles.xyz, proxmox.i.knowles.xyz | wernstrom :8006 |
| frigate.knowles.xyz | 192.168.1.4:5000 |
| go2rtc.i.knowles.xyz | 192.168.1.4:1984 |
| docker.i.knowles.xyz | Portainer 192.168.1.4:9443 |
| nginx.i.knowles.xyz | NPM admin 192.168.1.4:81 |
| router.i.knowles.xyz | OPNsense 192.168.1.1:443 |
| printer.i.knowles.xyz | printer 192.168.1.90:443 |
| genmon.knowles.xyz | generator monitor flexo, 192.168.1.6:443 |

All NPM certificates use DNS challenges (Cloudflare and Route 53), so nothing
needs inbound port 80.
