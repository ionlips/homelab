# *arr stack

## Table of contents

<!-- toc -->
- [Directory structure](#directory-structure)
- [Gluetun](#gluetun)
- [qBittorrent](#qbittorrent)
  - [What is the `network_mode` option?](#what-is-the-network_mode-option)
<!-- tocstop -->

## Directory structure

In terms of the directory structure, downloads and the media library must be on
the same file system, and containers must seem them through one mount.

```shell
sudo mkdir -p /data/{torrents/{complete/{movies,tv},incomplete},media/{movies,tv}}
sudo chown -R $USER:$USER /data
sudo chmod -R a=,a+rX,u+w,g+w /data
```

## Gluetun

Navigate to [Proton VPN](https://account.proton.me/u/2/vpn/dashboardV2) >
WireGuard and generate a new configuration:

1.  Give a name to the config to be generated: xps.
1.  Select platform: GNU/Linux.
1.  Select VPN options:
    -   Level for NetShield blocker filtering: No filter.
    -   Moderate NAT: Disabled.
    -   NAT-PMP (Port Forwarding): Enabled.
    -   VPN Accelerator: Enabled.
1.  Select a server to connect to: Standard server configs > Ireland > IE#31.

Copy the private key to an environment variable named `WIREGUARD_PRIVATE_KEY`.

```shell
sudo docker compose config --quiet
sudo docker compose up -d
sudo docker compose ps
```

Prove it works:

```shell
curl -s https://ipinfo.io/ip; echo
sudo docker run --rm --network=container:gluetun alpine wget -qO- https://ipinfo.io/ip; echo
```

The output from the above two commands should be different.

## qBittorrent

Force qBittorrent to go through Gluetun's network via `network_mode`. There is
no need to specify any ports since Gluetun publishes 8081. `TORRENTING_PORT` is
not required since Proton VPN will assign the port.

```shell
sudo docker compose config --quiet
sudo docker compose up -d
sudo docker compose ps
```

Check the IP address:

```shell
sudo docker exec qbittorrent curl -s https://ipinfo.io/ip; echo
```

It must be different to your home address.

Once confirmed, get the temporary password for the admin user:

```shell
sudo docker compose logs qbittorrent | grep -i password
```

Access qBittorrent via <http://192.168.4.42:8081>.

### What is the `network_mode` option?

As per Claude:

````ai
**It decides which network a container uses.** Normally, Compose gives each container its own network connection: its own private address, its own ports, and a route to the internet through your server. `network_mode` replaces that.

```yaml
    network_mode: "service:gluetun"
```

This says: "don't give qBittorrent a network of its own; put it inside the `gluetun` service's network."

Think of a container as a flat with its own front door. With this line, qBittorrent becomes a flatmate in Gluetun's flat, and the only way out is Gluetun's door, which leads to the VPN.

```text
Without:  qBittorrent → your router → internet          (home IP)
With:     qBittorrent → Gluetun → Proton → internet     (VPN IP)
```

This explains the other rules we've come across:

- **No `ports` on qBittorrent:** it has no door of its own, so its web page is published on Gluetun.
- **Radarr will use the host `gluetun`:** qBittorrent has no address of its own on the network.
- **If the VPN drops, torrents stop:** Gluetun's firewall blocks anything that isn't going through the tunnel, and qBittorrent has no other way out.
- **They can reach each other at `127.0.0.1`:** they count as the same machine for networking. Gluetun will use this to tell qBittorrent which port Proton assigned.

Only the network is shared. Their files, settings and processes stay separate.

There's one side effect: if Gluetun's container is **recreated**, qBittorrent is left attached to a network that no longer exists. If its web page stops responding after you change or update Gluetun, recreate both:

```bash
sudo docker compose up -d --force-recreate gluetun qbittorrent
```

It's the same thing you did earlier with `--network=container:gluetun` in the IP test, written the Compose way.
````
