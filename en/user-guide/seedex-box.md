# seedex-box

This page describes the `sdx` command on the router and the LuCI app.

## The `sdx` command

`sdx` is built around four services—`router`, `vpn`, `proxy`, and `dns`—plus `link`, the connection to your servers. Every command follows the same pattern:

* `sdx` shows the status of the router.
* `sdx <service>` shows the status of one service.
* `sdx <service> <action>` runs one action on one service.
* `sdx start`, `stop`, `restart`, `changes`, `apply`, `revert`, and `logs` cover every service. Other service actions need a service name.
* `sdx <service> help` lists the actions of a service.

### Apply changes

Changes that you make with `sdx`—adding, removing, enabling, updating, and changing settings—are pending until you apply them.

* `sdx apply` saves the pending changes and restarts the affected services.
* `sdx revert` drops the pending changes.
* `sdx changes` shows which entries and settings have changed, without their values.

Each of these works on one service (`sdx vpn apply`) or on all services. Until you apply them, the services run on the saved config: a `restart` leaves the pending changes out, while a reboot drops them. `sdx` keeps them apart from plain UCI, so `uci changes` doesn't list them.

{% hint style="warning" %}
In LuCI, each Seedex page shows its pending changes with **Apply** and **Revert** buttons. OpenWrt's own **Save & Apply** doesn't see them.
{% endhint %}

### Address entries

Entries—VPN and proxy configs, and router rules—are addressed by name. The `show`, `enable`, `disable`, and `remove` actions accept several entries at once.

### Actions of every service

* `sdx <service> start`, `stop`, and `restart` control the service. Without a service, `sdx restart` stops all four services and starts them in order: DNS, the tunnels, and then the router. Each service reports its outcome on a line of its own, such as `vpn: started`; a disabled service is skipped. The command fails if any service does.
* `sdx <service> enable` and `disable` keep the service on or off across reboots. `disable` also stops the service, and `enable` also starts it. With an entry name after the action, the action applies to the entry instead.
* `sdx <service> changes`, `apply`, and `revert` work as described in [Apply changes](#apply-changes).
* `sdx <service> logs` shows the log of one service. Add `-f` to follow it.
* `sdx <service> reset` asks for confirmation. Pass `--yes` or `-y` to skip the prompt in scripts. DNS and Link have no `reset`.

### Router-wide actions

* `sdx priority [<config> [<number>]]` sets the priority of a VPN or proxy config for the `priority` and `failover` modes of the watchdog: the higher the number, the more the tunnel is preferred; 0 is the default, and negative numbers are allowed. Without a number it shows the priority, and without a config it lists them all. The watchdog uses a new priority at its next check, without `sdx apply`.
* `sdx reserve <config> ...` keeps a tunnel out of the overlay, so only rules pinned to it with `iface=` use it — a work VPN stays for work traffic even when it is the fastest tunnel. `sdx unreserve` returns it to the pool. Both act at once, without `sdx apply`.
* `sdx import [--force] <path|link|url>` imports a config file, every config in a directory, a proxy share link, or a subscription address. A WireGuard (WG) or AmneziaWG (AWG) `.conf` file goes to `vpn`, a sing-box `.json` file goes to `proxy`, and a rules `.json` file goes to `router`. The file name becomes the entry name. A name that is already in use is refused, unless you pass `--force`.
  * `--force` replaces the entry of that name with the incoming one, which is how you refresh a subscription or a config you exported again. Like every other change, the replacement waits for `sdx apply`: the incoming file is kept beside the old one as `<name>.new`, the running service keeps the old one, and `sdx revert` drops the new one. The entry keeps the state you gave it, so a config you disabled stays disabled. A config that a link manages is never replaced this way: the next sync would undo your file, so change it on the server instead.
  * A rules file is refused the same way when it carries a rule name that exists. The check runs over the whole file first, so an import never leaves half of its rules behind.
  * Links: `vless://`, `trojan://`, `ss://`, `vmess://`, `hysteria2://` (`hy2://`), `tuic://`, and `anytls://`, as clients and panels share them. The link becomes a `proxy` config named after its `#tag`. A text file with one link per line imports every link.
  * Subscriptions: an `http://` or `https://` address is downloaded, then imported as its contents. Panels such as Marzban, 3x-ui, or Hiddify serve the link list base64-encoded, which the importer decodes. Quote the address, since it usually carries a query string:

    ```sh
    sdx import 'https://panel.example.com/sub/<token>'
    ```

    The configs are a snapshot: run the command again with `--force` to pick up what the panel has changed. Servers the panel has dropped stay on the router; remove them with `sdx proxy remove`.
  * Not supported in links: Shadowsocks plugins, VMess header obfuscation, Hysteria port ranges, and `pinSHA256`. Links for TLS protocols usually carry `insecure=1`, which skips certificate checks; a sing-box `.json` with the certificate is the safer form.
* `sdx logs` shows the Seedex lines of the system log, and `sdx logs -f` follows them. Use `logread` for detailed filtering.
* `sdx version` shows the installed package version.

## VPN

The VPN service runs WG and AWG tunnels. Each config is a tunnel of its own: a `.conf` with AWG obfuscation parameters comes up on an `awg` interface, a plain WG `.conf` on a `wg` interface. The router probes all of them and routes through the fastest live tunnel. Traffic enters a tunnel only through the router service, so starting VPN also starts the router and DNS services when they aren't running.

* `sdx vpn` shows whether the service runs and lists every config. `[*]` marks the config that carries traffic. Reachable configs show their RTT, and a config taken out of the overlay is marked `reserved`.
* `sdx vpn show [<name> ...]` lists the configs with their tunnel interface and file, or shows the named configs with their contents.
* `sdx vpn enable <name> ...` and `disable` switch configs on or off without removing them.
* `sdx vpn remove <name> ...` removes configs. Their files are deleted at the next start.
* `sdx vpn export` prints every config in a form that `sdx import` accepts.
* `sdx vpn reset [--yes]` stops the service and drops every config with its files.
* `sdx vpn config` prints the settings. `get <key>` reads one, `set <key>=<value> ...` changes them:
  * `mtu`: The tunnel MTU, `auto` by default. `auto` takes the uplink MTU toward the server less the tunnel overhead: 1420 on an ordinary 1500 uplink, 1412 on PPPoE. An AWG config with `S4` loses that padding too. A number sets the MTU for every tunnel.

  The `MTU` line of a config file takes precedence over this setting. To set one tunnel's MTU without touching its file, use `uci set seedex-vpn.<section>.mtu=<number>`, then `sdx vpn apply`. A link sync keeps it, while it rewrites the file. `sdx vpn show <name>` shows the MTU of a running tunnel.

## Proxy

The proxy service runs one sing-box instance that gives every config its own tunnel interface: `proxy0`, `proxy1`, and so on. The router treats them like the VPN tunnels — it probes each one, routes through the fastest, and pins a rule to any of them. A seedex-agent server's config carries all its protocols. Inside, sing-box measures them by URL test and keeps the interface on the fastest, while the router sees the config as one tunnel: the watchdog records the RTT through its interface, and `priority`, `reserve`, and `iface=` apply to it as a whole. Any config with several outbounds works the same way. Names are resolved by the router's DNS service. As with VPN, starting the proxy also starts the router and DNS services when they aren't running.

* `sdx proxy` shows whether the service runs and lists every config with its RTT. `[*]` marks the config that carries traffic, `reserved` a config taken out of the overlay. For a config with several protocols, the parentheses after the name hold the one sing-box sends the traffic through right now, for example `proxy (vless)`.
* `sdx proxy show [<name> ...]` lists the configs with their files, or shows the named configs with their outbounds.
* `sdx proxy enable <name> ...` and `disable` switch configs on or off. sing-box is rebuilt from the enabled configs at the next restart.
* `sdx proxy remove <name> ...` removes configs. Their files are deleted at the next start.
* `sdx proxy export` prints every config in a form that `sdx import` accepts.
* `sdx proxy reset [--yes]` stops the service and drops every config with its files.
* `sdx proxy config` prints the settings. `get <key>` reads one, `set <key>=<value> ...` changes them:
  * `log_level`: The sing-box verbosity: `error`, `warn`, `info`, `debug`, or `trace`.
  * `urltest_interval`: How often sing-box re-measures the protocols inside a config, for example `1m`. It fetches the router's `watchdog_url` to do so.

## Router

The router service decides where traffic goes: VPN and proxy only provide the tunnels, and the router service steers traffic into them. A default route sends all traffic either through the overlay or straight to the provider, and rules override it for specific domains, IP addresses, subnets, lists, or devices. A watchdog probes every tunnel and keeps the overlay traffic on a live one: the fastest, the one of the highest priority, or the current one until it fails. A kill switch makes sure that traffic meant for the overlay never leaves through the provider in the clear: when no overlay tunnel is up, those connections are blocked until one comes back. Explicitly direct rules still use the WAN.

When the provider offers no IPv6 but the active tunnel carries it, the router service announces an IPv6 default route to the LAN (`ra_default` in `dhcp.lan`). This way IPv6-only sites open through the overlay too. When the tunnel stops carrying IPv6 or the router service stops, the announcement is withdrawn. A `ra_default` that you set by hand stays untouched.

### Rules

A rule has a `type` that says what happens to the traffic that it matches:

* `overlay` sends the traffic through the tunnel.
* `direct` sends the traffic straight to the provider.
* `block` stops the domains from resolving and blocks connections to the IP addresses.

A rule matches either destinations or devices, never both. Device rules win over destination rules: a device pinned to `direct` stays direct even for domains that other rules send through the tunnel.

`iface=<config>` pins an `overlay` rule to one tunnel, named after its VPN or proxy config, instead of the fastest one. Pinned rules are matched before the rest; only a device rule of type `direct` comes first. When the watchdog finds that tunnel unreachable, the rule's traffic follows the overlay's default route until it answers again, and the kill switch still applies. A pinned tunnel stays in the overlay pool unless `reserve` takes it out:

```sh
sdx router add work type=overlay iface=awg-router domain=intranet.example.com
sdx router update work iface=
```

`dns=<server>` sends the rule's domains, its lists included, to its own DNS servers instead of the DNS service. A server is an IPv4 or IPv6 address, optionally followed by a port after `#`. Queries to these servers take the rule's path:

* A rule pinned with `iface=` asks through its tunnel, so a server inside a work network answers.
* An `overlay` rule asks through the overlay.
* A `direct` rule asks over the provider's line, even when `direct` is the default route. A CDN then picks a node close to the provider's address.

The queries go out as plain DNS. There is no fallback: while the rule's servers stay silent, its domains do not resolve, and they never reach the shared resolver. Block rules and device rules take no `dns`. `dns=default` hands the domains back to the DNS service:

```sh
sdx router add work type=overlay iface=office-wg domain=corp.example.com dns=10.0.0.53
sdx router add ru type=direct domain=kinopoisk.ru,ya.ru dns=77.88.8.8
sdx router update work dns=default
```

A matcher takes one value or several separated by commas and can be repeated.

Destination matchers:

* `domain=<domain>` matches the domain and its subdomains.
* `ip=<address or CIDR>` matches an IP address or range.
* `list_url=<url>` matches a text file with one domain or IP address per line. The file is downloaded when the service starts and then every `list_refresh` (for example `12h` or `1d`). Hosts-style files are accepted as they are.
* `list_path=<file>` matches the same kind of file from the router's file system.

Device matchers:

* `client_mac=<aa:bb:cc:dd:ee:ff>` matches every packet from that device.
* `client_ip=<address or CIDR>` matches every packet from that address or subnet: a guest VLAN, a device with a static address, or a client behind another router.

Examples:

```sh
sdx router add youtube type=overlay domain=youtube.com domain=googlevideo.com
sdx router add ads type=block list_url=https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts list_refresh=1d
sdx router add tv type=direct client_mac=aa:bb:cc:dd:ee:ff
sdx router add guests type=direct client_ip=10.0.20.0/24
```

{% hint style="info" %}
Ready-made lists by service, such as YouTube or Telegram, are at [iplist.opencck.org](https://iplist.opencck.org): pick a service and the text format, and give the URL to `list_url`, quoted because of the `&`. A rule holds one list; the domains and the IP ranges of a service are separate lists, so they take two rules. For example, YouTube through a tunnel:

```sh
sdx router add youtube type=overlay list_url='https://iplist.opencck.org/?format=text&data=domains&site=youtube.com' list_refresh=1d
sdx router add youtube-ip type=overlay list_url='https://iplist.opencck.org/?format=text&data=cidr4&site=youtube.com' list_refresh=1d
```
{% endhint %}

### Commands

* `sdx router` shows whether the service runs, the routing mode, the kill switch, the watchdog mode, and the rules.
* `sdx router show [<name> ...]` lists the rules, or shows every field of the named rules.
* `sdx router add <name> type=... [matchers]` adds a rule.
* `sdx router update <name> ...` changes a rule. It accepts `type=`, `name=`, `iface=`, `dns=`, and the list options, and edits the matcher lists `domain`, `ip`, `client_mac`, and `client_ip`:
  * `domain=<values>` replaces the list. An empty `domain=` empties it.
  * `add-domain=` adds to the list.
  * `del-domain=` removes from the list.
  * The same forms work for `ip`, `client_mac`, and `client_ip`.
* `sdx router enable <name> ...` and `disable` switch rules on or off.
* `sdx router remove <name> ...` removes rules.
* `sdx router export` prints the rules as JSON that `sdx import` accepts.
* `sdx router reset [--yes]` stops the service and drops every rule.
* `sdx router config` prints the settings. `get <key>` reads one, `set <key>=<value> ...` changes them:
  * `default_route`: Where unmatched traffic goes: `overlay` or `direct`.
  * `kill_switch`: `1` blocks traffic that is meant for the overlay when no overlay tunnel is up. `0` lets that traffic out through the provider in the clear.
  * `watchdog_interval`: The number of seconds between probes of the tunnels.
  * `watchdog_url`: The URL that the probes fetch. The `urltest` of Proxy uses it too, so after a change `sdx router apply` restarts Proxy when a config there holds several outbounds.
  * `watchdog_timeout`: The number of seconds before a probe counts as failed.
  * `watchdog_mode`: How the watchdog picks the tunnel. It compares the median RTT of the last three probes, and it leaves a tunnel at once when that tunnel stops answering.
    * `fastest` (default) moves to a tunnel that is faster by more than `watchdog_tolerance` in `watchdog_checks` probes in a row. Priorities play no part.
    * `priority` moves to a tunnel of higher priority (see `sdx priority`) once it has answered `watchdog_checks` probes in a row, and never for speed.
    * `failover` never moves while the current tunnel answers, so open connections are never cut.

    When the current tunnel fails, `fastest` takes the fastest answering tunnel, while `priority` and `failover` take the one of the highest priority and, among equals, the fastest.
  * `watchdog_tolerance`: How many milliseconds faster another tunnel must be in `fastest` mode, 100 by default.
  * `watchdog_checks`: How many probes in a row the better tunnel must win before the switch, 3 by default. At the default 30-second interval that is a minute and a half.

`sdx router apply` changes the rules in place. The table, the route, and the tunnels stay up, and dnsmasq restarts only when the domains change. The addresses of a domain you add by hand join its rule at once. Its subdomains match once a client asks for them again, within the `max_ttl` of the DNS service. To skip the wait, flush the DNS cache on the device or restart the browser. Removing a domain clears the addresses of the other domains of that type, which then gather again: a client that keeps an address cached bypasses the rule for a while. The `watchdog_*` settings take effect at the next probe, while a change of `default_route` or `kill_switch` restarts the service.

`sdx router restart` keeps the rules and the route until the new start replaces them, so no traffic slips past the tunnel.

## DNS

The DNS service is the resolver of the whole network. Queries leave encrypted, and through the tunnel when one is up, whichever the default route. This way the provider can neither block DNS nor rewrite its answers for blocked sites. With no tunnel up, DNS goes over the provider's line, so the router can still resolve and bring the tunnels up. With interception enabled, the router handles standard DNS requests from devices that try to resolve on their own.

* `sdx dns` shows whether the service runs, the upstream, the resolver, the interception, and `max_ttl`.
* `sdx dns config` prints the settings. `get <key>` reads one, `set <key>=<value> ...` changes them:
  * `upstream`: Where the router sends queries.
    * `encrypted` uses DNS-over-HTTPS to the resolver: through the tunnel when one is up, and over the provider's line otherwise.
    * `plain` uses the resolver's classic DNS over the same path.
    * `provider` uses whatever the provider handed out, untouched, always over the provider's line: the provider's DNS answers only its own users. For a blocked site the provider may answer with the address of its stub page, so overlay domain rules for blocked sites do not work with `provider`.
  * `resolver`: `cloudflare`, `quad9`, or `google`. Ignored with `provider`.
  * `intercept`: `1` redirects DNS on port 53 from the network into the router and refuses DNS-over-TLS on port 853. It cannot transparently intercept arbitrary DNS-over-HTTPS traffic, so a device that uses its own DoH resolver can bypass DNS-based domain rules. `0` leaves devices alone.
  * `max_ttl`: How many seconds a device may keep an answer cached, 300 by default. After a change to the rules, devices ask for the addresses again within this time, and until then a new domain rule misses them. dnsmasq keeps the true TTL in its own cache, so the upstream gets no more queries. `0` hands out the true TTL.

{% hint style="info" %}
To make clients that use known DoH endpoints fall back to the router's DNS, add a `block` router rule for those endpoint domains. Use `domain=` entries or a `list_url`/`list_path` list, for example `dns.google`, `cloudflare-dns.com`, and the concrete hosts you use under `doh.*`. Exclude the resolver used by the router itself: blocking `cloudflare-dns.com` while `resolver=cloudflare`, for example, breaks its encrypted upstream. This only covers known domain-based endpoints; a client can still use an unknown endpoint or a hard-coded IP address.
{% endhint %}

{% hint style="warning" %}
dnsmasq also asks the servers listed in `/etc/config/dhcp` (`list server` in the `dnsmasq` section), alongside the resolver of the DNS service. They get classic DNS through the tunnel, not DNS-over-HTTPS, and their answers mix with the resolver's. For `encrypted` to be the only upstream, remove them: `uci delete dhcp.@dnsmasq[0].server; uci commit dhcp; /etc/init.d/dnsmasq restart`.
{% endhint %}

## Link

A link is the connection to a server that runs seedex-agent. You pair once. From then on, the router pulls the VPN and proxy configs selected for that link from the server every 30 minutes and on demand. Configs that a link delivers are ordinary `vpn` and `proxy` entries marked as managed by that link: the link updates them, removes them when the server drops them, and leaves configs that you imported by hand alone.

A server offers one proxy config, `<server>-proxy`, with all its protocols. It used to offer a config per protocol, `<server>-<protocol>`. The first sync after the server update carries the selection over to the new config, along with the rules pinned by `iface=`, the highest `priority` of the old ones, and `reserve` when all of them were reserved. The old entries are removed after that. Update the router before the server: an older router knows nothing of the move and drops the link's proxy configs until you select the new one with `sdx link select`.

{% hint style="warning" %}
Treat a router token as full access to the server's VPN and proxy services. One server is one circle of trust: do not pair routers that you do not trust with each other to the same server. Link does not expose the server's `firewall` or `link` commands, but this does not make the token suitable for separating mutually untrusted routers.
{% endhint %}

* `sdx link` lists every link: whether the last sync succeeded, the URL, how many configs the link manages, and when it last synced.
* `sdx link add <name> <url> <token> <fingerprint>` pairs with a server. `sdx link add <router>` on the server prints the exact command. The fingerprint pins the server's certificate, and the token identifies the router. When the server offers configs, the command continues with `sdx link select` so that you can pick the ones to import.
* `sdx link show [<name> ...]` shows the links saved on the router, without their tokens.
* `sdx link offers <name>` lists what the server offers. `[*]` marks the configs that the router has imported.
* `sdx link select <name> [<config> ... | --all | --none]` chooses which of the offered configs to import. Without arguments, the command opens a menu: move with the arrow keys, toggle a config with Space, select all with `a`, clear with `n`, confirm with Enter, or cancel with `q`. With names, the command selects those configs. `--all` imports everything that the server offers, including configs added later. `--none` clears the selection without the menu, for scripts. The choice is kept. Deselected configs are removed and selected configs are added as pending changes, which `sdx apply` saves and applies. Nothing is imported until you select something.
* `sdx link sync [<name>]` pulls the configs for one link or for all enabled links. Changed configs are replaced, added configs are imported, dropped configs are removed, and the services that changed are restarted.
* `sdx link disable <name>` pauses sync for a link and removes the configs it delivered. The pairing and the config selection stay. Cron and bulk sync skip the link. While it is paused, sync by name, config selection, and requests to the server through CLI or LuCI ask you to enable the link first. The link list shows it as disabled.
* `sdx link enable <name>` lifts the pause and syncs the link right away, importing the selected configs again.
* `sdx link run <name> [<command> ...]` runs an allowed server `sdx` command. For example, `sdx link run agent` shows the server's status, `sdx link run agent vpn add awg phone` adds a client, and `sdx link run agent proxy add vless 443` adds a protocol. When a command changes the configs, the router syncs right away. The server accepts status, `help`, `version`, and global `start`, `stop`, or `restart`; for `vpn` and `proxy`, it also accepts `config`, `rotate`, `add`, and `remove`. Its own `link` and `firewall` commands stay out of reach. Before a remote `rotate`, the router asks for confirmation; in a script, pass `--yes` right after the action: `sdx link run agent vpn rotate --yes awg`. It needs both the router and the server updated.
* `sdx link remove <name>` unpairs and drops every config that the link delivered.

## LuCI

The **Services > Seedex** menu mirrors `sdx`. Each page shows **Unsaved changes** with **Apply** and **Revert** buttons, and **Changes not applied yet** when the service runs with older settings than the saved ones.

### Status

The **Uplink** section shows the provider's line and the tunnel the overlay runs through, with their RTT. For a proxy config, the parentheses hold the protocol sing-box chose. The **Services** section lists the services with **Start**, **Stop**, and **Restart** buttons. **Start all**, **Stop all**, and **Restart all** act on every service at once, like `sdx start`, `sdx stop`, and `sdx restart`.

![The Status tab: the uplink and the services](../../assets/status.png)

### VPN

Manages the VPN configs: add, edit, enable, disable, remove, plus reserve and unreserve for keeping a tunnel out of the overlay. The edit dialog sets the tunnel's priority. The **VPN settings** section sets the tunnel MTU.

![The VPN tab: the config list](../../assets/vpn.png)

To add a VPN config, select **Add config**, enter its file name and paste the contents of the WG or AWG `.conf` file, then select **Import**. The `.conf` extension is added when it is missing.

![Add a VPN config: file name and config contents](../../assets/vpn_add.png)

### Proxy

Manages the proxy configs the same way, and the sing-box settings.

![The Proxy tab: the config list and the settings](../../assets/proxy.png)

To add a proxy config, select **Add config** and either paste a supported share link or enter a file name and paste a sing-box JSON config. A share link provides its own name; a missing `.json` extension is added to a file name.

![Add a proxy config: share link or sing-box JSON](../../assets/proxy_add.png)

### Router

Manages the rules and the router settings.

![The Router tab: the rules table and the settings](../../assets/router.png)

To add a rule, select **Add rule**, choose its type, and fill in destination or device matchers. A rule may match destinations or devices, but not both. Leave **Tunnel** empty to use the fastest live overlay tunnel, or name a VPN or proxy config to pin the rule to it. **DNS** takes the rule's own DNS servers, while `default` leaves its domains to the DNS service.

![Add a router rule: type, tunnel, and matchers](../../assets/router_add.png)

### DNS

Manages the DNS settings: upstream, resolver, interception, and `max_ttl`.

![The DNS tab: the settings](../../assets/dns.png)

### Link

Manages the servers: add, remove, sync, and pick the configs to import.

![The Link tab: the servers table](../../assets/link.png)

### System

Imports a config file, resets a service, and shows the logs.

![The System tab: import, reset, and logs](../../assets/system.png)

## Updating

Seedex installs from its own feed, so the package manager updates it like any other OpenWrt package. Update the Seedex packages by name: a bare `opkg upgrade` touches the system packages too, which OpenWrt advises against.

On OpenWrt 24.10 (opkg):

```sh
opkg update
opkg upgrade seedex-box luci-app-seedex
```

On OpenWrt 25.x and later (apk):

```sh
apk update
apk upgrade seedex-box luci-app-seedex
```

LuCI does the same: under **System → Software**, click **Update lists**, then update the packages on the **Updates** tab.

The update replaces the package on disk, but the running services keep the previous version. Restart them:

```sh
sdx restart
```

Settings, rules, and VPN and proxy configs survive the update.

{% hint style="warning" %}
A firmware upgrade (`sysupgrade`) removes every package installed on top of the firmware, Seedex and AmneziaWG included. The settings stay: `/etc/config` and `/etc/seedex` carry over to the new firmware. After a firmware upgrade, run the installer again.
{% endhint %}

The installer restores the feeds, the keys, and the packages, and Seedex picks up the saved settings:

```sh
wget -O - https://feed.seedex.net/install.sh | sh
```
