# Tor Configuration — Tier 1: Maximum Anonymity (Paranoid)

This preset prioritizes maximum metadata resistance, strict non-14-Eyes jurisdiction enforcement, full stream isolation, connection padding, and DPI evasion over speed or battery life.

---

## 1. Transport Selection: Why Snowflake?

For the entry layer, we use **Snowflake**. Unlike static bridges (`obfs4` or `WebTunnel`) tied to a fixed server IP, Snowflake routes your entry traffic through ephemeral WebRTC peer-to-peer proxies operated by volunteers worldwide. To your ISP and DPI systems, the traffic looks like a standard encrypted WebRTC audio/video call.

### Where to Get Snowflake Bridges?
InviZible Pro already includes two official built-in Snowflake bridge lines (pre-configured below). Unlike `obfs4` or `WebTunnel`, Snowflake bridges are **not** distributed via the Telegram bot (`@GetBridgesBot`). If you ever need updated Snowflake bridge lines, fetch them directly from official Tor Project sources:
* **Official Tor Browser / Tor Project Repository (`torrc` bridge templates):** https://torproject.org
* **Official Tor Snowflake Documentation:** https://torproject.org

---

## 2. How to Apply This Config

1. Open **InviZible Pro**.
2. Open the side menu (`≡`) → **Settings** → **Tor Settings**.
3. Scroll down to **Edit `tor.conf`** (or **Manual `tor.conf` configuration**).
4. Copy the complete configuration below using the copy button in the top-right corner of the code block and paste it entirely, replacing the existing contents.
5. Save and restart the **Tor** module on the **MAIN** tab.

*(Note: Ensure the path in `ClientTransportPlugin snowflake exec ...` matches your device's installation path if you updated the APK manually, though InviZible Pro usually maps `libsnowflake.so` automatically when Snowflake is selected in the GUI).*

---

## 3. Complete `tor.conf` (Tier 1: Maximum Anonymity)

```ini
RunAsDaemon 0
AvoidDiskWrites 1
AutomapHostsOnResolve 1
AutomapHostsSuffixes .exit, .onion
ExcludeExitNodes {us},{gb},{ca},{au},{nz},{de},{fr},{nl},{dk},{no},{se},{be},{it},{es},{ru},{by},{kz}
StrictNodes 0
TransPort 9040
DNSPort 127.0.0.1:5400
DNSPort [::1]:5400
SOCKSPort 127.0.0.1:9050 IsolateDestAddr IsolateDestPort
SOCKSPort [::1]:9050 IsolateDestAddr IsolateDestPort
HardwareAccel 1
Schedulers Vanilla
ClientOnly 1
ExitPolicy reject *:*
ExitPolicy reject6 *:*
GeoIPFile /data/user/0/pan.alexander.tordnscrypt/app_data/tor/geoip
GeoIPv6File /data/user/0/pan.alexander.tordnscrypt/app_data/tor/geoip6
DataDirectory /data/user/0/pan.alexander.tordnscrypt/tor_data
VirtualAddrNetworkIPv4 10.192.0.0/10
VirtualAddrNetworkIPv6 [FC00::]/8
Log notice file /data/user/0/pan.alexander.tordnscrypt/logs/Tor.log
ConnectionPadding 1
ReducedConnectionPadding 0
NewCircuitPeriod 30
MaxCircuitDirtiness 300
EnforceDistinctSubnets 1
HTTPTunnelPort 8118 IsolateDestAddr IsolateDestPort
DormantCanceledByStartup 1
DormantClientTimeout 15 minutes
CircuitsAvailableTimeout 86400
ClientUseIPv4 1
ClientUseIPv6 0
UseBridges 1
ClientTransportPlugin snowflake exec /data/app/~~gzpheu86-4xgKjV-yLO39w==/pan.alexander.tordnscrypt-BEUXJUc0IkhADPbD1iu3RA==/lib/arm/libsnowflake.so -max 1 -log /data/user/0/pan.alexander.tordnscrypt/logs/Snowflake.log
Bridge snowflake 192.0.2.3:80 2B280B23E1107BB62ABFC40DDCC8824814F80A72 fingerprint=2B280B23E1107BB62ABFC40DDCC8824814F80A72 url=https://torproject.net ampcache=https://ampproject.org fronts=https://google.com,cdn.ampproject.org utls-imitate=hellorandomizedalpn covertdtls-config=randomizemimic ice=stun:https://nextcloud.com,stun:stun.sipgate.net:10000,stun:https://epygi.com,stun:stun.uls.co.za:3478,stun:https://voipgate.com,stun:stun.bethesda.net:3478,stun:https://mixvoip.com
Bridge snowflake 192.0.2.4:80 8838024498816A039FCBBAB14E6F40A0843051FA fingerprint=8838024498816A039FCBBAB14E6F40A0843051FA url=https://torproject.net ampcache=https://ampproject.org fronts=https://google.com,cdn.ampproject.org utls-imitate=hellorandomizedalpn covertdtls-config=randomizemimic ice=stun:https://nextcloud.com,stun:stun.sipgate.net:10000,stun:https://epygi.com,stun:stun.uls.co.za:3478,stun:https://voipgate.com,stun:stun.bethesda.net:3478,stun:https://mixvoip.com
```

---

## 4. Line-by-Line Technical Breakdown

* `RunAsDaemon 0` — Keeps Tor running in the foreground thread managed directly by InviZible Pro's service controller.
* `AvoidDiskWrites 1` — Minimizes flash storage writes, keeping circuit states and keys in RAM to reduce forensic artifacts.
* `AutomapHostsOnResolve 1` & `AutomapHostsSuffixes .exit, .onion` — Maps `.onion` and `.exit` requests internally to virtual IP ranges, preventing DNS leaks for hidden services.
* `ExcludeExitNodes {us},{gb},...` — Strictly forbids Tor from selecting Exit Nodes in 14-Eyes intelligence alliance countries as well as RU/BY/KZ.
* `StrictNodes 0` — Allows Tor to use intermediate/entry hops freely so Snowflake bridges are never dropped due to country filters, while still respecting `ExcludeExitNodes`.
* `TransPort 9040` — Local transparent proxy port used by InviZible Pro's VPN/firewall engine to route system-wide TCP traffic into Tor.
* `DNSPort 127.0.0.1:5400` / `[::1]:5400` — Local Tor DNS listener for internal `.onion` resolution and fallback DNS routing.
* `SOCKSPort 127.0.0.1:9050 IsolateDestAddr IsolateDestPort` — Local SOCKS5 interface with strict stream isolation: every distinct destination IP and port gets its own separate 3-hop Tor circuit, preventing cross-site correlation.
* `HardwareAccel 1` — Enables OpenSSL hardware cryptographic acceleration (AES-NI / ARMv8 Crypto Extensions).
* `Schedulers Vanilla` — Uses Tor's standard deterministic circuit scheduler.
* `ClientOnly 1`, `ExitPolicy reject *:*`, `ExitPolicy reject6 *:*` — Hardens the device strictly as a client, blocking any relay or exit traffic from passing through your phone.
* `GeoIPFile` / `GeoIPv6File` / `DataDirectory` — Points Tor to InviZible Pro's internal country databases and state directory.
* `VirtualAddrNetworkIPv4 10.192.0.0/10` / `VirtualAddrNetworkIPv6 [FC00::]/8` — Private virtual subnets assigned to `.onion` hosts resolved via `AutomapHostsOnResolve`.
* `Log notice file ...` — Outputs standard bootstrap progress (`0%` to `100%`) without logging sensitive payload or destination details.
* `ConnectionPadding 1` & `ReducedConnectionPadding 0` — Enforces full padding cells between the client and guard node to obfuscate packet timing and volume against traffic analysis.
* `NewCircuitPeriod 30` — Evaluates and builds fresh preemptive circuits every 30 seconds.
* `MaxCircuitDirtiness 300` — Forces circuit rotation every 5 minutes (300 seconds) for new streams instead of the default 10 minutes.
* `EnforceDistinctSubnets 1` — Prevents Tor from selecting two nodes in the same `/16` IPv4 subnet within a single circuit (mitigates Sybil/AS-level correlation).
* `HTTPTunnelPort 8118 IsolateDestAddr IsolateDestPort` — Local HTTP CONNECT proxy with full destination IP/port circuit isolation.
* `DormantCanceledByStartup 1`, `DormantClientTimeout 15 minutes`, `CircuitsAvailableTimeout 86400` — Prevents Tor from entering sleep mode prematurely on mobile networks and keeps pre-built circuits warm.
* `ClientUseIPv4 1` & `ClientUseIPv6 0` — Forces IPv4-only transport for bridges and relays, preventing broken IPv6 routes or leaks on mobile carriers.
* `UseBridges 1` — Enforces bridge-only entry so your ISP never sees direct connections to public Tor guard nodes.
* `ClientTransportPlugin snowflake exec ... -max 1` — Launches the Snowflake pluggable transport binary (`-max 1` optimizes WebRTC peer stability on mobile connections).
* `Bridge snowflake ...` — Configures domain fronting (`cdn.ampproject.org` / `https://google.com`), randomized uTLS fingerprints (`hellorandomizedalpn`), randomized DTLS mimicry (`randomizemimic`), and decentralized STUN servers.

---

## 5. Custom Upstream SOCKS5 Proxy & Multi-Hop Cascades

In **Tor Settings → Custom SOCKS5 Proxy**, you can force Tor to connect to its entry node *through* a local SOCKS5 proxy (`You → SOCKS5 [1] → Tor`).

### Why Standard Tor Exit Nodes Are Not Enough for Maximum Anonymity
If you stop at a standard Tor Exit Node (`You → SOCKS5 [1] → Tor`), you still face two major weaknesses:
1. **Exit Node Hostility:** Over 90% of public Tor exit nodes are flagged, throttled, or blocked with endless CAPTCHAs.
2. **End-to-End Timing Correlation:** An adversary monitoring both your entry point and the Tor exit node can correlate traffic bursts mathematically.

To eliminate both problems, use a **dual-proxy cascade** where a second, independent SOCKS5 proxy sits at the application level (`You → SOCKS5 [1] → Tor → SOCKS5 [2]`, configured inside Telegram or your browser):
* **Zero Correlation:** Entry and exit flows are completely decoupled across different networks.
* **Clean Reputation:** Target servers see a clean residential/gateway IP instead of a blacklisted Tor exit node—nobody even knows you are using Tor.

### The Zero-Cost Cryptographic Solution: Nym Mixnet via Pollux
Trusted no-log SOCKS5 proxies usually cost money and require KYC. Instead, use the **Nym Mixnet** via **[Pollux](https://github.com)** (a lightweight SOCKS5 client for Nym where I am a contributor):
* **5-Hop Sphinx Routing:** Traffic is wrapped in layered Sphinx packets of uniform size and routed through 5 independent mixnodes.
* **Cover Traffic & Packet Mixing:** Nodes inject dummy cover traffic and shuffle packet timing/order, defeating even global passive adversaries.
* **Clean Exit Gateways:** Nym Network Requesters provide clean egress IPs without Tor exit blacklists.
* **Modern Transport & Post-Quantum Crypto:** Supports QUIC/HTTP3 anti-censorship framing and post-quantum hybrid key exchange (Lewes / ML-KEM).

**Deployment Rule:**