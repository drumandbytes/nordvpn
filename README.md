# nordvpn

[![Build](https://github.com/drumandbytes/nordvpn/actions/workflows/build.yml/badge.svg)](https://github.com/drumandbytes/nordvpn/actions/workflows/build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A minimal, actively-rebuilt container image for the official [NordVPN](https://nordvpn.com/) Linux client, installed fresh from `repo.nordvpn.com`'s apt repo on every build, shipped on [distroless](https://github.com/GoogleContainerTools/distroless) with no shell, no package manager, and no systemd. Works as a regular VPN tunnel sidecar, a [Meshnet](https://meshnet.nordvpn.com/) node, or both at once; nothing is enabled unless you ask for it.

## Why this exists

The most widely used community image, [`bubuntux/nordvpn`](https://github.com/bubuntux/nordvpn) (about 800 stars), is archived and its README says the repository is not maintained (as of November 2026). The Meshnet-specific images, [`MattsTechInfo/Meshnet`](https://github.com/MattsTechInfo/Meshnet) and [`DPflasterer/nordvpn-meshnet`](https://github.com/DPflasterer/nordvpn-meshnet), were last updated in February and August 2025. There's nothing complex to the client itself: install the official `nordvpn` package, run `nordvpnd` in the foreground instead of under systemd, drive it with the CLI; so this image just does that, and a weekly GitHub Actions build keeps it tracking whatever's current in NordVPN's `stable` apt channel.

How it differs:

- **Maintained and rebuilt weekly**, installed fresh from NordVPN's apt repo, with a tracked upstream version.
- **Distroless, no shell**: about 40% smaller than the full Debian image, with a much smaller CVE surface (details below).
- **A small Go entrypoint as PID 1** instead of shell scripts; it reaps the child processes `nordvpnd` leaves behind.
- **Meshnet and plain VPN in one image**, and it can run as a gluetun-style sidecar with an allowlist and kill switch (see Usage).

## How it's built

Three-stage `Dockerfile`:

1. **`deb-builder`** (`debian:trixie-slim`): installs the real `nordvpn` package plus `iptables`/`iproute2`/`wireguard-tools`/`nftables`/`procps` via apt. Each of the latter two packages was added after something `nordvpnd` shells out to by bare name (PATH lookup) turned out to be missing: `nft` for firewall/routing setup during `connect`, `sysctl` for interface tuning, `ps` for norduserd's own process check, invisible until that specific code path was actually exercised.
2. **`go-builder`**: compiles a small Go binary (`main.go`) that replaces the old shell `entrypoint.sh`/`healthcheck.sh`. Distroless has no shell at all, so the entrypoint has to be a real binary.
3. **Final stage**: `gcr.io/distroless/base-debian13`: no apt, no shell, no package manager. Just the specific binaries and shared libraries this needs, `COPY`'d in explicitly from `deb-builder` (the exact file list came from inspecting the real package with `dpkg -L nordvpn` and each binary's actual dependency graph with `ldd`, not guessed), plus the compiled entrypoint from `go-builder`.

The result is an image about 40% smaller with a much smaller CVE surface than the full Debian image, since most of Debian's own userland, and its steady stream of base-package CVEs, never reaches the final image.

The Go entrypoint also does one thing the old shell version didn't: since it's PID 1, it reaps any child process `nordvpnd` spawns and abandons (`nordfileshare`, `norduserd`, `openvpn`) instead of letting them accumulate as zombies, and forwards `SIGTERM`/`SIGINT` to `nordvpnd` properly.

## Usage

### Regular VPN tunnel (e.g. as a torrent client's network)

```sh
docker run -d \
  --cap-add=NET_ADMIN --cap-add=NET_RAW \
  --device=/dev/net/tun \
  --sysctl net.ipv6.conf.all.disable_ipv6=1 --sysctl net.ipv4.conf.all.arp_ignore=1 \
  -e NORDVPN_TOKEN=<your access token> \
  -e NORDVPN_CONNECT=Netherlands \
  ghcr.io/drumandbytes/nordvpn:latest
```

Other containers attach to its network namespace, same as any VPN sidecar:

```sh
docker run -it --net=container:<this container's name> -d your/other-image
```

### As a gluetun-style VPN sidecar

Kill switch on, cluster traffic and probe ports allowed through, connected before the other containers start using the network:

```sh
docker run -d \
  --cap-add=NET_ADMIN --cap-add=NET_RAW \
  --device=/dev/net/tun \
  --sysctl net.ipv6.conf.all.disable_ipv6=1 --sysctl net.ipv4.conf.all.arp_ignore=1 \
  -e NORDVPN_TOKEN=<your access token> \
  -e NORDVPN_ALLOWLIST="subnet 10.244.0.0/16; subnet 10.96.0.0/12; port 8080" \
  -e NORDVPN_SET="killswitch on; protocol nordlynx" \
  -e NORDVPN_CONNECT=Netherlands \
  ghcr.io/drumandbytes/nordvpn:latest
```

Don't combine this with `lan-discovery on`: the client then silently drops private (10/8, 172.16/12, 192.168/16) subnets from the allowlist, which in a pod means the cluster CIDRs. Both variables only ever reach `nordvpn set` and `nordvpn allowlist add`/`remove all`. The image stays shell-less, and on a restart with a persisted `/var/lib/nordvpn` the client's "already set / already on the allowlist" replies are treated as success.

### Meshnet node

```sh
docker run -d \
  --cap-add=NET_ADMIN --cap-add=NET_RAW \
  --device=/dev/net/tun \
  -e NORDVPN_TOKEN=<your access token> \
  -e NORDVPN_SET="post-quantum off" \
  -e NORDVPN_MESHNET=on \
  -e NORDVPN_NICKNAME=my-device \
  ghcr.io/drumandbytes/nordvpn:latest
```

Generate an access token: NordVPN account → Meshnet (or VPN) → Manual setup → Access token.

### Environment variables

| Variable | Description |
|----------|--------------|
| `NORDVPN_TOKEN` | Access token used to log in. Required unless a session is already persisted in a mounted `/var/lib/nordvpn`. |
| `NORDVPN_CONNECT` | Connects to a VPN server. Empty value = recommended server; otherwise a country/city/server/group, anything `nordvpn connect` itself accepts. Unset by default (no VPN tunnel). Flags pass through too: `--group Double_VPN Netherlands`. |
| `NORDVPN_MESHNET` | `on` to enable Meshnet. Unset/anything else = off. |
| `NORDVPN_NICKNAME` | Sets this device's Meshnet nickname (`nordvpn meshnet set nickname`). Only applies when `NORDVPN_MESHNET=on`. Without one, every restart can show up as a new device unless state is persisted. |
| `NORDVPN_FIREWALL` | `on` or `off`. Unset by default, which leaves the client's own default behavior alone. If you're using `NORDVPN_MESHNET=on` **without** `NORDVPN_CONNECT` (Meshnet only, no VPN exit server), you probably want this set to `off` explicitly, since the killswitch otherwise blocks the container's normal non-tunnel traffic. |
| `NORDVPN_LOG_LEVEL` | `debug`, `info` (default), `warn`, or `error`. `nordvpnd` defaults to its most verbose (`debug`) when it can't find a log-level file to read, which is always true on a fresh container; this just writes one before starting the daemon. |
| `NORDVPN_SET` | `;`-separated settings, each passed to `nordvpn set`: e.g. `killswitch on; protocol nordlynx; post-quantum on`. Anything `nordvpn set` accepts works (client 6.0 removed `technology` and `obfuscate`: use `protocol nordlynx\|openvpn_udp\|openvpn_tcp\|nordwhisper`). Applied after login and before `NORDVPN_CONNECT`. Client 6.x enables post-quantum by default. It works only with standard NordLynx servers, and the `openvpn_*` protocols and Meshnet refuse to run while it is on, so set `post-quantum off` first (the entrypoint warns if Meshnet is requested while it is still on). |
| `NORDVPN_ALLOWLIST` | `;`-separated entries, each passed to `nordvpn allowlist add`: e.g. `subnet 10.244.0.0/16; port 8080`. Applied **before** `NORDVPN_SET`, so a kill switch never cuts off what you allowlist. Replaces the whole allowlist each start (set it empty to clear); unset leaves it alone. |

### Persisting device/session identity

Mount a volume at `/var/lib/nordvpn` to keep the same login and Meshnet device (and any peer permissions granted to it) across container restarts.

### Kubernetes

```yaml
containers:
  - name: nordvpn
    image: ghcr.io/drumandbytes/nordvpn:latest
    securityContext:
      capabilities:
        add: ["NET_ADMIN", "NET_RAW"]
    env:
      - name: NORDVPN_TOKEN
        valueFrom:
          secretKeyRef:
            name: nordvpn-token
            key: token
      - name: NORDVPN_MESHNET
        value: "on"
      - name: NORDVPN_FIREWALL
        value: "off"
    volumeMounts:
      - name: dev-net-tun
        mountPath: /dev/net/tun
      - name: nordvpn-state
        mountPath: /var/lib/nordvpn
    livenessProbe:
      exec:
        command: ["/entrypoint", "healthcheck"]
      initialDelaySeconds: 30
      periodSeconds: 30
volumes:
  - name: dev-net-tun
    hostPath:
      path: /dev/net/tun
  - name: nordvpn-state
    persistentVolumeClaim:
      claimName: nordvpn-state
```

To share this container's network, put the other containers in the same Pod spec: containers in a Pod share a network namespace natively, with no extra config.

The host kernel needs the iptables/netfilter modules, because the NordVPN client uses `iptables` internally to route and firewall its traffic.

**Container sysctls.** Connecting makes `nordvpnd` write `net.ipv6.conf.all.disable_ipv6=1` and `net.ipv4.conf.all.arp_ignore=1` (Meshnet also `net.ipv4.conf.all.rp_filter=2`), and it aborts the connect if a write fails. `/proc/sys` is read-only in unprivileged containers, even for a write that changes nothing, so without help `NORDVPN_CONNECT` fails with `sysctl: permission denied`. The image's `sysctl` wrapper accepts a write whose value is already in place, so preset the values at container start: `--sysctl net.ipv6.conf.all.disable_ipv6=1 --sysctl net.ipv4.conf.all.arp_ignore=1` as in the examples above (`rp_filter` is already 2 by default on Docker). In Kubernetes these go in `securityContext.sysctls`, which needs the kubelet to allow them (`--allowed-unsafe-sysctls=net.ipv6.conf.all.*,net.ipv4.conf.all.*`). `securityContext.privileged: true` also works, without presets. If you'd rather not preset `arp_ignore`, `NORDVPN_SET="arp-ignore off"` skips that write, at the cost of that protection.

### Extracting the WireGuard key (e.g. for gluetun)

NordLynx is WireGuard underneath, so once connected the private key and assigned address are readable with `wg` (included in this image):

```sh
docker run -d --name nordvpn-keygen \
  --cap-add=NET_ADMIN --cap-add=NET_RAW --device=/dev/net/tun \
  -e NORDVPN_TOKEN=<your access token> -e NORDVPN_CONNECT= \
  ghcr.io/drumandbytes/nordvpn:latest
docker exec nordvpn-keygen wg show nordlynx private-key
docker exec nordvpn-keygen ip -4 addr show nordlynx   # the /32 address to pair with it
docker rm -f nordvpn-keygen
```

## Building locally

```sh
docker build -t nordvpn .
```

## Verifying the image

Every published image carries a signed SLSA build provenance attestation
(generated by GitHub Actions, stored alongside the image in GHCR):

```sh
gh attestation verify oci://ghcr.io/drumandbytes/nordvpn:latest --owner drumandbytes
```

This confirms the image was built from this repo by the `Build` workflow, and
not pushed from anywhere else.

## How it was made

Built with the help of an AI coding assistant (Claude). I review and test what gets published.

## License

MIT, see [LICENSE](LICENSE). Not affiliated with or endorsed by Nord Security.
