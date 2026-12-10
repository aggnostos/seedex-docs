# seedex-agent

This page describes the `sdx` command on the server.

## The `sdx` command

`sdx` on the server is built around three services—`vpn`, `proxy`, and `link`—and follows the same pattern as on the router:

* `sdx` shows the status of the server.
* `sdx <service>` shows the status of one service.
* `sdx <service> <action>` runs one action on one service.
* `sdx start`, `stop`, `restart`, and `logs` cover every service. Other service actions need a service name.
* `sdx <service> help` lists the actions of a service.

From the router, `sdx link run <name> ...` can show the server status and run a restricted set of
`vpn` and `proxy` commands. Server-wide `firewall` commands and the server's own `link` commands
are not available over Link.

### Actions of every service

* `sdx <service> start`, `stop`, and `restart` control the service. Without a service, they act on all three and print one line per service, such as `vpn: started`. Services that aren't configured are skipped, as are units disabled in systemd. The command fails if any service does. The installer enables the services but doesn't start them, and a VPN protocol doesn't start when its first client is added: run `sdx start` after the first `add`.
* `sdx logs` shows the log of every service, and `sdx <service> logs` the log of one. Add `-f` to follow it. Logs are kept in journald, so use `journalctl` for detailed filtering.

Actions that can't be undone—`rotate` and `remove --all`—ask for confirmation. Pass `--yes` or `-y` right after `rotate`, or after `remove --all`, to skip the prompt in scripts.

### Server-wide actions

* `sdx firewall setup` configures the firewall for the ports in use, and `sdx firewall status` shows the firewall.
* `sdx ip-sync` writes the current server IP into the VPN client configs after the address changes. Keys and ports stay the same. A router gets the new configs at the next sync if its link URL still reaches the server. Proxy configs need no update: they take the address at export.
* `sdx version` prints the installed agent version.

## VPN

The VPN service runs WireGuard (WG) and AmneziaWG (AWG) servers, one per protocol: `awg` (AWG, with obfuscation parameters generated for the installation so that no two servers look alike on the wire) and `wg` (plain WG, for clients that don't speak AWG). Each protocol has its own port, subnet, and interface, and comes up when its first client is added.

{% hint style="warning" %}
Plain WG is recognized by deep packet inspection: on networks that filter it, the handshake goes through and the tunnel dies seconds later. From Russia and similar networks, use `awg`. Use `wg` on networks without such filtering, or to check a server before its clients are set up.
{% endhint %}

* `sdx vpn` shows whether the service runs and lists the configured protocols with their ports and clients.
* `sdx vpn add <protocol> [<name>]` adds a client. It generates the keys and a preshared key, assigns the next free address, adds a peer to the running interface without restarting it, and writes a client config. The first client also sets the protocol up but doesn't start it. Without a name, clients are numbered.
* `sdx vpn remove <protocol> <name> ...` revokes one or more clients of that protocol. To revoke every client of the protocol, use `sdx vpn remove <protocol> --all` without client names.
* `sdx vpn config [<protocol>]` shows the server address, ports, public keys, and clients. Private keys are not shown.
* `sdx vpn export [<protocol> [<name> ...]] [-o <dir> | --output <dir>]` exports client configs in the `.conf` format that `sdx import` accepts. For example, `sdx vpn export wg phone laptop -o ./configs` writes both configs as `<server>-<protocol>-<name>.conf` files. Omit the names to export all clients of the protocol, or omit the protocol to export all VPN clients. Without an output directory, the command prints the configs. With a link, the router pulls the configs itself.
* `sdx vpn rotate [--yes] [<protocol>]` generates new server keys and, for `awg`, new obfuscation parameters. Every client of the protocol stops working. Add the clients again.
* `sdx vpn start`, `stop`, and `restart` take an optional protocol.

Seedex adds a systemd drop-in that puts the messages of each protocol into `sdx vpn logs`. If you retire a protocol for good, remove its drop-in by hand. For example, for `wg`:

```sh
rm -r /etc/systemd/system/wg-quick@wg0.service.d
systemctl daemon-reload
```

## Proxy

The proxy service is a sing-box server with the protocols that you pick: `vless` (Reality), `trojan`, `shadowsocks`, `shadowtls`, `vmess`, `hysteria2`, `tuic`, and `anytls`.

* `sdx proxy` shows whether the service runs and lists the protocols with their ports.
* `sdx proxy add <protocol> <port>` adds a protocol on a port. It generates the credentials, opens the port, and restarts sing-box, or starts it if it isn't running.
* `sdx proxy remove <protocol> ...` removes one or more protocols and closes their ports.
* `sdx proxy config` shows the server address, ports, and protocol settings. Credentials are not shown: `sdx proxy export` provides them.
* `sdx proxy export [<protocol>] [-o <dir> | --output <dir>]` produces a client `.json` config that `sdx import` accepts on the router. Without a protocol, it is one config, `<server>-proxy`, with every protocol: the client measures them by URL test and goes through the fastest. With a protocol, it is a `<server>-<protocol>` config for that one alone. Without `-o` the config is printed, so `sdx proxy export > proxy.json` yields a ready file.
* `sdx proxy export [<protocol>] --link` prints share links instead, for phone and desktop apps. Links for TLS protocols carry `insecure=1` because a link can't hold the certificate; the `.json` form pins it. ShadowTLS has no link form.
* `sdx proxy export [<protocol>] --link --base64` encodes the same links as a subscription body, which is what panels serve. `sdx import` on the router takes it as a file or over HTTP.
* `sdx proxy rotate [--yes] [<protocol>]` generates credentials again for one protocol or for all protocols. The ports don't change.

## Link

The link service is the API that the router pairs with. The router pulls its configs from it and runs `sdx` on the server through it. It listens on port 8282 unless the installer was given another one:

```sh
SEEDEX_LINK_PORT=9443 wget -O - https://github.com/aggnostos/seedex-agent/releases/latest/download/install.sh | bash
```

{% hint style="warning" %}
Treat a router token as full access to the server's VPN and proxy services. One server is one circle of trust: do not pair routers that you do not trust with each other to the same server. Link does not expose the server's `firewall` or `link` commands, but this does not make the token suitable for separating mutually untrusted routers.
{% endhint %}

The port is written into the systemd unit at that point, so setting the variable later changes nothing.

* `sdx link` shows whether the service runs, the port, the certificate fingerprint, and the paired routers.
* `sdx link add <router>` pairs a router. It issues a token and prints the token, the fingerprint, and the exact `sdx link add` command for the router. The token is shown once.
* `sdx link remove <router> ...` unpairs one or more routers. Their tokens stop working.
* `sdx link rotate [--yes]` generates the API certificate again. Every router must pair again with the resulting fingerprint.

The agent checks all names before removing entries or exporting selected VPN
configs.
