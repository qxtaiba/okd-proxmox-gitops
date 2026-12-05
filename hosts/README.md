# Host-level network config

Config that lives on hosts outside the cluster, so nothing reconciles it.
These files are the source of truth; copy them over by hand after editing.

## DNS split

| Zone | Served by | File |
|---|---|---|
| `grappleberry.k8s.local` (API, apps, nodes) | bastion dnsmasq | `bastion/dnsmasq.d/okd-grappleberry.conf` |
| `grappleberry.xyz`, infra names, internet | Firewalla | `firewalla/dnsmasq_local/grappleberry` |
| `grappleberry.k8s.local` from the LAN | Firewalla → bastion | `firewalla/dnsmasq_local/grappleberry-k8s` |
| `unifi` (device inform host) | Firewalla | `firewalla/dnsmasq_local/unifi` |

Cluster nodes use the bastion (`192.168.227.20`) as their resolver; it answers
its own zone and forwards the rest to the Firewalla.

## Applying

Bastion, `/etc/dnsmasq.d/`:

    sudo cp /etc/dnsmasq.d/okd-grappleberry.conf /etc/dnsmasq.backup/okd-grappleberry.conf.$(date +%Y%m%d%H%M)
    sudo install -m 644 okd-grappleberry.conf /etc/dnsmasq.d/
    sudo dnsmasq --test && sudo systemctl restart dnsmasq

Never leave backups inside `/etc/dnsmasq.d/`: dnsmasq loads every file there.

Firewalla, `/home/pi/.firewalla/config/dnsmasq_local/` and `user_crontab`:

    /home/pi/firerouter/platform/gold/bin/u22/dnsmasq --test -C /home/pi/firerouter/etc/dnsmasq.dns.br0.conf --conf-dir=/home/pi/.firewalla/config/dnsmasq_local
    sudo systemctl restart firerouter_dns
    /home/pi/firewalla/scripts/update_crontab.sh   # after changing user_crontab

Test before restarting: a rejected option stops `firerouter_dns` and takes DNS
down for the whole LAN. Restart `firerouter_dns`, not the legacy `firemasq`.
This dnsmasq build has no `use-stale-cache`, and Firewalla pins
`max-cache-ttl` so `min-cache-ttl` is rejected.
