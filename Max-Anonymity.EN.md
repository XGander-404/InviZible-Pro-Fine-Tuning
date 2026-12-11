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

## 6. SNI Spoofing Strategy: High-Entropy SNI Pool Rotation (Author's Methodology)

**SNI (Server Name Indication)** is sent in plaintext during a standard TLS handshake, revealing the target domain to your ISP. **SNI Spoofing** in InviZible Pro fragments or decoys TLS ClientHello packets using whitelisted domains so DPI systems cannot classify your encrypted tunnel.

To defeat behavioral traffic analysis at the DPI level, I developed my own practical methodology — **High-Entropy SNI Pool Rotation** *(I will be publishing a dedicated repository soon with a deep technical breakdown, statistical modeling, and automated rotation scripts for this technique)*:

* **The Default Trap (10–20 static domains):** Using a small static list creates a predictable Markov chain. DPI classifiers quickly detect that your device repeatedly hits the exact same 15 domains at unnatural intervals—creating a unique behavioral fingerprint.
* **The ~150-Domain Pool:** Load a diverse pool of **~150 legitimate, high-traffic domains** (regional portals, CDNs, news, cloud infrastructure). The large pool spreads transitions randomly across time, mimicking natural human browsing entropy.
* **Daily Mutation:** Add and remove **5–20 domains every day** to break long-term statistical profiling by ISP middleboxes.

### Recommended 150-Domain SNI Pool Template (EU / Global Mix)

To build a high-entropy SNI list, combine three distinct categories:
1. **Local / Regional High-Traffic Domains (~70%):** Predominantly domains from your country or region (for example, European news portals, e-commerce, telecom, and public infrastructure) so your TLS traffic blends into standard domestic ISP telemetry.
2. **Global CDN & Tech Giants (~25%):** Infrastructure domains (Microsoft, Google, Apple, Cloudflare, Akamai, AWS) that generate constant background noise on any smartphone.
3. **2–3 Niche / Hobby Domains (~5%):** Specific interest domains (for example, Xiaomi ecosystem sites) to simulate a realistic human behavioral profile for ISP DPI classifiers.

*(Copy this 150-domain list into **InviZible Pro → Tor Settings → SNI Spoofing**, then add/remove 5–20 domains daily):*

```text
europa.eu,euronews.com,politico.eu,spiegel.de,zeit.de,faz.net,sueddeutsche.de,tagesschau.de,heise.de,golem.de,computerbase.de,chip.de,t-online.de,web.de,gmx.net,srf.ch,nzz.ch,blick.ch,20min.ch,swissinfo.ch,galaxus.ch,digitec.ch,post.ch,sbb.ch,swisscom.ch,sunrise.ch,yle.fi,hs.fi,is.fi,iltalehti.fi,verkkokauppa.com,tori.fi,posti.fi,elisa.fi,telia.fi,svt.se,dn.se,svd.se,aftonbladet.se,expressen.se,blocket.se,prisjakt.nu,postnord.se,ruv.is,visir.is,mbl.is,nos.nl,nu.nl,tweakers.net,bol.com,coolblue.nl,marktplaats.nl,postnl.nl,kpn.com,ziggo.nl,lemonde.fr,lefigaro.fr,france24.com,ovhcloud.com,scaleway.com,orange.fr,free.fr,elpais.com,elmundo.es,corriere.it,repubblica.it,ansa.it,bbc.com,theguardian.com,reuters.com,dw.com,amazon.de,amazon.fr,ebay.de,zalando.de,otto.de,idealo.de,mediamarkt.de,saturn.de,lidl.de,ikea.com,booking.com,airbnb.com,ryanair.com,lufthansa.com,swiss.com,flixbus.com,deutschebahn.com,spotify.com,soundcloud.com,deezer.com,netflix.com,twitch.tv,dailymotion.com,vimeo.com,proton.me,tuta.com,mailbox.org,posteo.de,infomaniak.com,hetzner.com,netcup.de,ionos.de,strato.de,microsoft.com,office.com,live.com,bing.com,windowsupdate.com,azure.com,github.com,githubusercontent.com,google.com,googleapis.com,gstatic.com,googleusercontent.com,youtube.com,googlevideo.com,android.com,apple.com,icloud.com,mzstatic.com,cdn-apple.com,cloudflare.com,https://cloudflare.com,akamai.net,akamaized.net,fastly.net,amazonaws.com,cloudfront.net,mozilla.org,firefox.com,wikipedia.org,wikimedia.org,reddit.com,stackexchange.com,stackoverflow.com,medium.com,substack.com,steampowered.com,steamcommunity.com,discord.com,telegram.org,signal.org,whatsapp.net,mi.com,xiaomi.com,miui.com,xiaomiyoupin.com
```

---

## 7. Snowflake Rendezvous Point & STUN Server Hardening

When using **Snowflake** bridges, two additional settings in **Tor Settings** control how your device negotiates WebRTC sessions and contacts the Tor broker:

### 1. Rendezvous Point (`AMP` / `CDN77` / `AMAZON`)
This setting controls **Domain Fronting** when reaching the Snowflake broker (`snowflake-broker.torproject.net`). Your ISP sees an encrypted TLS connection to a major CDN while the true destination stays hidden inside the encrypted HTTP `Host` header:
* **`AMP` (Recommended):** Routes broker handshake traffic through Google AMP (`cdn.ampproject.org`). It blends into massive global mobile traffic and is extremely difficult for ISPs to block without breaking mobile web search.
* **`CDN77`:** Good alternative European CDN front if `AMP` experiences temporary throttling.
* **`AMAZON`:** Avoid on restrictive networks, as AWS CloudFront IP ranges are frequently targeted by broad DPI blocks.

### 2. Snowflake STUN Servers
STUN servers allow WebRTC to discover your external NAT port mapping and establish a peer-to-peer connection with a Snowflake volunteer. While STUN servers cannot see your Tor payload, they do see your real IP address and the initiation of a WebRTC session:
* **Remove US-based or noisy corporate servers** (such as `stun.bethesda.net` or `stun.uls.co.za`) from the default list.
* **Keep European / independent STUN nodes**, prioritizing port `443` (`stun.nextcloud.com:443`) so WebRTC signaling blends with standard HTTPS ports:

```text
stun.nextcloud.com:443,stun.sipgate.net:10000,stun.voipia.net:3478,https://antisip.com,stun.epygi.com:3478,https://mixvoip.com
```

---

## 8. Final GUI & Quick Settings Checklist (OPSEC Isolation)

To prevent identity correlation and accidental leaks outside the tunnel, configure the following toggles in **InviZible Pro**:

1. **Quick Settings (Main Screen / Side Drawer):**
   * **Route All Traffic Through Tor (Transparent Proxy):** **Enabled** (forces all non-excluded apps through `TransPort 9040`).
   * **Autostart Tor (Start on Boot):** **Enabled** (prevents clearnet traffic bursts when the device reboots).
   * **Block Traffic When Tor is Not Ready (Kill Switch / Strict Firewall):** **Enabled** (drops packets immediately if Tor is bootstrapping or rotating circuits).
2. **Compartmentalization — Exclude KYC & Real-Identity Apps:**
   * **Never mix your real identity with your anonymous Tor identity.** Open **InviZible Pro → Tor Settings → Exclude Apps from Tor (Bypass)** and exclude applications that already know your legal identity:
     * Banking and fintech apps
     * Government portals and mobile carrier apps
     * KYC-verified exchanges, delivery apps tied to your home address, and personal SIM-bound messengers
   * Routing KYC apps through Tor does **not** make them anonymous (they already have your passport/phone number)—it only links your Tor exit node activity to your real-world identity and triggers security freezes.
3. **Exclude Local Proxy Engines (`Termux` / `LxBox`):**
   * If you run **Pollux** (Nym Mixnet) or custom proxy cores inside **Termux**, add **Termux** to the VPN/Tor exclusion list so local loopback traffic (`127.0.0.1`) communicates cleanly without routing loops.

## DNScrypt : Tier 1 (paranoid)

# Maximum Anonymity — DoTor + DNSCrypt + DoMix

### Android Privacy Architecture | InviZible Pro | Nym Mixnet

---

## 1. DoTor — Tor Network Protection

DoTor is the optional first transport-protection layer of this architecture. It uses the Tor network to protect Pollux's initial connections to Nym gateways and other required infrastructure.

Tor provides a local SOCKS5 proxy that can be used by Pollux through a proxy-chaining utility. This helps prevent the ISP from directly observing Pollux's initial gateway connections.

### Tor Configuration

```text
TransPort 9040
DNSPort 127.0.0.1:5400
SOCKSPort 127.0.0.1:9050
ClientOnly 1
ExitPolicy reject *:*
AvoidDiskWrites 1
AutomapHostsOnResolve 1
```

### Configuration Explanation

| Parameter | Explanation |
|---|---|
| `TransPort 9040` | Opens the transparent TCP proxy port on 9040. |
| `DNSPort 127.0.0.1:5400` | Opens the local Tor DNS interface on port 5400. |
| `SOCKSPort 127.0.0.1:9050` | Creates the local SOCKS5 endpoint. |
| `ClientOnly 1` | Prevents Tor from operating as a relay for other users. |
| `ExitPolicy reject *:*` | Prevents this Tor instance from accepting exit-relay traffic. |
| `AvoidDiskWrites 1` | Reduces Tor's disk writes where supported. |
| `AutomapHostsOnResolve 1` | Enables automatic mapping of resolved hostnames to Tor virtual addresses. |

### DoTor Operation

1. Start Tor inside InviZible Pro.
2. Verify that the SOCKS5 endpoint `127.0.0.1:9050` is available.
3. Start Pollux through Tor when using the optional startup protection.
4. Verify that Pollux establishes its local SOCKS5 endpoint.

DoTor and DoMix have different responsibilities:

- **DoTor:** Protects initial connections to Nym infrastructure.
- **DoMix:** Transports DNSCrypt upstream traffic through Nym Mixnet.

Tor is not automatically an additional hop for every DNS query simply because its DNSPort is enabled.

---

## 2. DNSCrypt — Encrypted DNS Resolution 

DNSCrypt is the central DNS processing component.

It receives DNS requests from InviZible Pro, applies the configured server selection, filtering, caching and security policies, and sends requests to compatible upstream DNS services.

The architecture combines:

- DNSCrypt encryption and authentication.
- DNSSEC validation.
- Anonymized DNSCrypt relays.
- DNS over HTTPS (DoH).
- Oblivious DNS over HTTPS (ODoH).
- HTTP/3 transport where supported.
- Nym Mixnet transport through Pollux.

### Complete DNSCrypt Configuration

The following configuration preserves the supplied parameter order, values and section structure.

```toml
ipv4_servers = true
ipv6_servers = true
require_dnssec = true
require_nolog = true
require_nofilter = false
block_ipv6 = false
force_tcp = true
server_names = ['ibksturm', 'nwps.fi', 'dnscry.pt-zurich-ipv4', 'dnscry.pt-zurich-ipv6', 'dnscry.pt-helsinki-ipv4', 'dnscry.pt-helsinki-ipv6', 'dnscry.pt-hafnarfjordur-ipv4', 'dnscry.pt-hafnarfjordur-ipv6', 'odoh-tiarap.org']
disabled_server_names = []
listen_addresses = ['127.0.0.1:5355', '[::1]:5355']
max_clients = 250
#user_name = '0'
dnscrypt_servers = true
doh_servers = false
odoh_servers = true
timeout = 10000
keepalive = 30
netprobe_timeout = 0
log_level = 2
log_file = '/data/user/0/pan.alexander.tordnscrypt/logs/DnsCrypt.log'
use_syslog = false
cert_refresh_delay = 240
dnscrypt_ephemeral_keys = true
tls_disable_session_tickets = true
bootstrap_resolvers = ['9.9.9.9:53', '185.95.218.42:53', '[2620:fe::fe]:53', '[2a05:fc84::42]:53']
netprobe_address = '9.9.9.9:53'
block_unqualified = true
block_undelegated = true
reject_ttl = 10
ignore_system_dns = true
http3 = true
log_files_max_size = 1
log_files_max_age = 7
log_files_max_backups = 1
cache = true
cache_size = 4096
cache_min_ttl = 2400
cache_max_ttl = 86400
cache_neg_ttl = 60
cache_neg_max_ttl = 600
forwarding_rules = 'forwarding-rules.txt'
cloaking_rules = 'cloaking-rules.txt'
proxy = 'socks5://127.0.0.1:1080'
[captive_portals]
map_file = 'captive-portals.txt'
[dns64]
#prefix = ['64:ff9b::/96']
[local_doh]
#listen_addresses = ['127.0.0.1:3000']
#path = '/dns-query'
#cert_file = 'localhost.pem'
#cert_key_file = 'localhost.pem'
[query_log]
format = 'tsv'
file = '/data/user/0/pan.alexander.tordnscrypt/cache/query.log'
ignored_qtypes = ['DNSKEY', 'NS']
[nx_log]
format = 'tsv'
file = '/data/user/0/pan.alexander.tordnscrypt/cache/nx.log'
[blocked_names]
blocked_names_file = 'blacklist.txt'
[blocked_ips]
blocked_ips_file = 'ip-blacklist.txt'
[allowed_names]
allowed_names_file = 'whitelist.txt'
[sources]
[sources.'public-resolvers']
urls = ['https://githubusercontent.com', 'https://dnscrypt.info', 'https://dnscrypt.info']
minisign_key = 'RWQf6LRCGA9i53mlYecO4IzT51TGPpvWucNSCh1CBM0QTaLn73Y7GFO3'
cache_file = 'public-resolvers.md'
refresh_delay = 72
prefix = ''
[sources.'relays']
urls = ['https://githubusercontent.com', 'https://dnscrypt.info', 'https://dnscrypt.info']
cache_file = 'relays.md'
minisign_key = 'RWQf6LRCGA9i53mlYecO4IzT51TGPpvWucNSCh1CBM0QTaLn73Y7GFO3'
refresh_delay = 72
prefix = ''
[sources.'odoh-servers']
urls = ['https://githubusercontent.com', 'https://dnscrypt.info', 'https://dnscrypt.info']
cache_file = 'odoh-servers.md'
minisign_key = 'RWQf6LRCGA9i53mlYecO4IzT51TGPpvWucNSCh1CBM0QTaLn73Y7GFO3'
refresh_delay = 72
prefix = ''
[sources.'odoh-relays']
urls = ['https://githubusercontent.com', 'https://dnscrypt.info', 'https://dnscrypt.info']
cache_file = 'odoh-relays.md'
minisign_key = 'RWQf6LRCGA9i53mlYecO4IzT51TGPpvWucNSCh1CBM0QTaLn73Y7GFO3'
refresh_delay = 72
prefix = ''
[broken_implementations]
fragments_blocked = ['cisco', 'cisco-ipv6', 'cisco-familyshield', 'cisco-familyshield-ipv6', 'cleanbrowsing-adult', 'cleanbrowsing-adult-ipv6', 'cleanbrowsing-family', 'cleanbrowsing-family-ipv6', 'cleanbrowsing-security', 'cleanbrowsing-security-ipv6']
[anonymized_dns]
skip_incompatible = true
routes = [
{ server_name = 'ibksturm', via=['anon-tidepeers', 'anon-scaleway-ams', 'dnscry.pt-anon-hafnarfjordur-ipv4'] },
{ server_name = 'nwps.fi', via=['anon-dnswarden-swiss', 'anon-scaleway-ams', 'anon-tidepeers'] },
{ server_name = 'dnscry.pt-zurich-ipv4', via=['anon-tidepeers', 'anon-scaleway-ams', 'dnscry.pt-anon-helsinki-ipv4'] },
{ server_name = 'dnscry.pt-zurich-ipv6', via=['anon-tidepeers-ipv6', 'anon-scaleway-ams-ipv6', 'dnscry.pt-anon-helsinki-ipv6'] },
{ server_name = 'dnscry.pt-helsinki-ipv4', via=['anon-dnswarden-swiss', 'anon-tidepeers', 'anon-scaleway-ams'] },
{ server_name = 'dnscry.pt-helsinki-ipv6', via=['dnscry.pt-anon-zurich-ipv6', 'anon-tidepeers-ipv6', 'anon-scaleway-ams-ipv6'] },
{ server_name = 'dnscry.pt-hafnarfjordur-ipv4', via=['anon-dnswarden-swiss', 'anon-tidepeers', 'anon-scaleway-ams'] },
{ server_name = 'dnscry.pt-hafnarfjordur-ipv6', via=['dnscry.pt-anon-zurich-ipv6', 'anon-tidepeers-ipv6', 'anon-scaleway-ams-ipv6'] },
{ server_name = 'odoh-tiarap.org', via=['odohrelay-crypto-sx', 'odohrelay-numa'] }
]
[static]
```

---

## 3. Complete Explanation of DNSCrypt Parameters

### 3.1. IP Versions and DNS Security Filters

| Parameter | Explanation |
|---|---|
| `ipv4_servers = true` | Allows DNS servers reachable over IPv4. |
| `ipv6_servers = true` | Allows DNS servers reachable over IPv6. |
| `require_dnssec = true` | Requests DNS servers with DNSSEC support when automatic server selection is used. |
| `require_nolog = true` | Requests servers declaring that they do not log DNS queries. This is a provider policy, not independently verified proof. |
| `require_nofilter = false` | Does not require servers to be free of their own filtering systems. |
| `block_ipv6 = false` | Does not block IPv6 DNS responses through this setting. |
| `force_tcp = true` | Forces supported upstream DNS connections to use TCP. |

**Important:** Explicitly listed `server_names` are not automatically filtered by the `require_*` selection criteria. The listed servers must therefore be checked individually for their DNSSEC, logging and filtering properties.

### 3.2. DNS Server Selection

| Parameter | Explanation |
|---|---|
| `server_names` | Defines the DNS servers available to the proxy. |
| `disabled_server_names` | Contains server names explicitly excluded from selection. |
| `listen_addresses` | Defines the local IPv4 and IPv6 addresses on which DNSCrypt receives DNS requests. |
| `max_clients` | Allows up to 250 simultaneous clients. |
| `#user_name = '0'` | Commented-out option. It does not currently change the operating system user. |

### 3.3. DNS Protocol Selection

| Parameter | Explanation |
|---|---|
| `dnscrypt_servers = true` | Enables DNSCrypt server discovery and selection. |
| `doh_servers = false` | Disables ordinary DoH servers from source-based server selection. |
| `odoh_servers = true` | Enables ODoH server discovery and selection. |

These settings allow DNSCrypt and ODoH to coexist as different resolution mechanisms.

### 3.4. Connection and Timeout Settings

| Parameter | Explanation |
|---|---|
| `timeout = 10000` | Maximum DNS request timeout: 10 seconds. |
| `keepalive = 30` | HTTP connection keepalive interval. |
| `netprobe_timeout = 0` | Configures the network probe timeout according to the installed version's behavior. |
| `log_level = 2` | Sets logging verbosity. |
| `log_file` | Defines the DNSCrypt log file location. |
| `use_syslog = false` | Disables system logging through syslog. |
| `cert_refresh_delay = 240` | Sets the certificate refresh interval. |

### 3.5. Cryptographic and TLS Settings

| Parameter | Explanation |
|---|---|
| `dnscrypt_ephemeral_keys = true` | Enables ephemeral keys for supported DNSCrypt sessions. |
| `tls_disable_session_tickets = true` | Disables TLS session tickets for supported TLS connections. |

These options provide additional cryptographic session protection. They do not replace encryption, certificate validation or correct relay configuration.

### 3.6. Bootstrap Resolvers

`bootstrap_resolvers` defines DNS servers used for initial hostname resolution when the proxy needs to resolve infrastructure addresses.

Configured entries:

- `9.9.9.9:53`
- `185.95.218.42:53`
- `[2620:fe::fe]:53`
- `[2a05:fc84::42]:53`

`netprobe_address = '9.9.9.9:53'` specifies the address used for network connectivity testing.

**Privacy consideration:** Bootstrap resolution is a separate initialization stage. The SOCKS5 proxy setting must not be assumed to tunnel every bootstrap request automatically.

### 3.7. DNS Query Restrictions

| Parameter | Explanation |
|---|---|
| `block_unqualified = true` | Blocks incomplete domain names that are not fully qualified. |
| `block_undelegated = true` | Blocks queries for names that are not properly delegated in DNS. |
| `reject_ttl = 10` | Sets the TTL for rejected DNS responses to 10 seconds. |
| `ignore_system_dns = true` | Prevents the proxy from relying on DNS servers supplied by the operating system. |

### 3.8. HTTP/3

`http3 = true` enables HTTP/3 support for compatible DoH connections.

HTTP/3 uses QUIC over UDP, usually on port 443, rather than TCP.

It can provide better performance in some network conditions. However, the setting does not guarantee that every DNS request uses HTTP/3.

Because this configuration also enables `force_tcp`, compatibility and actual transport selection must be verified with the installed dnscrypt-proxy version.

### 3.9. Log Rotation

| Parameter | Explanation |
|---|---|
| `log_files_max_size = 1` | Sets the maximum log-file size according to the version's configured size unit. |
| `log_files_max_age = 7` | Retains log files for up to seven days. |
| `log_files_max_backups = 1` | Keeps one backup log file. |

### 3.10. DNS Cache

| Parameter | Explanation |
|---|---|
| `cache = true` | Enables local DNS response caching. |
| `cache_size = 4096` | Sets cache capacity to 4096 entries. |
| `cache_min_ttl = 2400` | Sets the minimum positive cache lifetime to 2400 seconds. |
| `cache_max_ttl = 86400` | Sets the maximum positive cache lifetime to 86400 seconds. |
| `cache_neg_ttl = 60` | Sets the negative-cache TTL to 60 seconds. |
| `cache_neg_max_ttl = 600` | Sets the maximum negative-cache TTL to 600 seconds. |

Caching is particularly useful with Nym Mixnet because the first uncached query can have noticeable additional latency.

Repeated requests can be answered locally without requiring another trip through the mixnet.

### 3.11. Forwarding and Cloaking

| Parameter | Explanation |
|---|---|
| `forwarding_rules` | Specifies the file containing custom DNS forwarding rules. |
| `cloaking_rules` | Specifies the file containing DNS cloaking rules. |

Forwarding rules can direct selected domains to particular DNS destinations. Cloaking rules can override DNS responses for selected names.

### 3.12. SOCKS5 Proxy — DoMix Connection

```toml
proxy = 'socks5://127.0.0.1:1080'
```

This is one of the most important lines in the entire configuration.

It tells DNSCrypt to use the local SOCKS5 endpoint provided by Pollux for supported upstream connections.

The address consists of:

- `socks5://` — SOCKS5 protocol.
- `127.0.0.1` — Local device address.
- `1080` — Pollux listening port.

This line connects DNSCrypt with Pollux. Without a running and reachable Pollux instance, the intended DoMix transport cannot operate.

---

## 4. Additional Configuration Sections

### [captive_portals]

`map_file = 'captive-portals.txt'`

Defines the file containing mappings for operating-system connectivity checks and captive portal detection.

### [dns64]

`#prefix = ['64:ff9b::/96']`

This option is commented out. DNS64 prefix configuration is therefore not explicitly enabled.

DNS64 is useful in certain IPv6-only environments where IPv4 destinations need to be represented through synthesized IPv6 addresses.

### [local_doh]

The following options are commented out:

- `listen_addresses` — Local DoH listening address.
- `path` — URL path for the local DoH endpoint.
- `cert_file` — TLS certificate.
- `cert_key_file` — TLS private key.

The section does not currently configure a separate local DoH server.

### [query_log]

| Parameter | Explanation |
|---|---|
| `format = 'tsv'` | Stores query logs in tab-separated format. |
| `file` | Specifies the query log location. |
| `ignored_qtypes = ['DNSKEY', 'NS']` | Excludes DNSKEY and NS query types from this query log. |

**Privacy consideration:** Query logging is enabled. Local logging can retain information about requested domains, even if upstream communication is encrypted.

### [nx_log]

| Parameter | Explanation |
|---|---|
| `format = 'tsv'` | Uses tab-separated logging. |
| `file` | Specifies the location of the NXDOMAIN log. |

NXDOMAIN logging records unsuccessful DNS name lookups.

### [blocked_names]

`blocked_names_file = 'blacklist.txt'`

Defines the file containing domain names that should be blocked.

### [blocked_ips]

`blocked_ips_file = 'ip-blacklist.txt'`

Defines the file containing IP addresses that should be blocked.

### [allowed_names]

`allowed_names_file = 'whitelist.txt'`

Defines the file containing domain names permitted by the configured name-filtering rules.

### [sources]

This section defines the remote lists used to discover DNS servers and relays.

#### [sources.'public-resolvers']

- `urls` — Locations from which public resolver lists are retrieved.
- `minisign_key` — Public verification key used to authenticate signed list data.
- `cache_file` — Local filename used to store the resolver list.
- `refresh_delay = 72` — Refresh interval of 72 hours.
- `prefix = ''` — No additional server-name prefix.

#### [sources.'relays']

Defines the source for Anonymized DNSCrypt relays.

Its parameters serve the same functions as those in `public-resolvers`.

#### [sources.'odoh-servers']

Defines the source for ODoH target servers.

#### [sources.'odoh-relays']

Defines the source for ODoH relay servers.

**Important:** The URLs shown in the supplied configuration must be checked before deployment. `https://githubusercontent.com` is not the standard raw resolver-list endpoint. A valid source URL must point to an actual resolver-list file.

### [broken_implementations]

`fragments_blocked` contains DNS resolver implementations that should be excluded because of known compatibility problems with the relevant fragmentation behavior.

The list includes Cisco and CleanBrowsing variants.

This is a compatibility exclusion list, not a general-purpose domain blacklist.

### [anonymized_dns]

This section defines the routes used for Anonymized DNS.

`skip_incompatible = true` tells DNSCrypt to skip servers that cannot be anonymized instead of silently connecting to them directly.

`routes` defines the anonymizing relay path for each selected DNS server.

Each route contains:

- `server_name` — Destination DNS server.
- `via` — Configured anonymizing relay sequence.

For example:

```toml
{ server_name = 'ibksturm', via=['anon-tidepeers', 'anon-scaleway-ams', 'dnscry.pt-anon-hafnarfjordur-ipv4'] }
```

This means that requests for the selected resolver are intended to use the specified anonymizing relays rather than connecting directly to the resolver.

The same principle applies to the other configured routes.

The ODoH route is separate:

```toml
{ server_name = 'odoh-tiarap.org', via=['odohrelay-crypto-sx', 'odohrelay-numa'] }
```

It identifies the ODoH target and its configured relay path.

### [static]

This section allows manually defined static DNS server entries.

It is empty in the supplied configuration.

---

## 5. DNS Security Technologies

### DNSSEC — Domain Name System Security Extensions

DNSSEC protects the authenticity and integrity of signed DNS records.

It allows a validating resolver to detect forged or modified DNS responses.

DNSSEC does not encrypt DNS traffic and does not hide the domain being requested.

### DNS Filtering

DNS filtering controls which DNS names or addresses can be resolved.

This architecture has several filtering mechanisms:

- Resolver-level filtering through provider policies.
- `blocked_names` for domain-based blocking.
- `blocked_ips` for IP-based blocking.
- `allowed_names` for permitted names.
- `broken_implementations` for excluding incompatible resolver implementations.

Filtering is different from encryption: encryption protects communication, while filtering controls resolution.

---

## 6. Anonymized DNSCrypt — DNS Traffic Through Anonymizing Relays

Anonymized DNSCrypt is a DNS privacy mechanism that separates the user's network address from the destination resolver.

Instead of connecting directly to the DNSCrypt resolver, the client uses anonymizing relays.

### General Request Path

```text
Client
  |
  v
Anonymizing Relay 1
  |
  v
Anonymizing Relay 2
  |
  v
DNSCrypt Resolver
```

The relay infrastructure forwards encrypted DNS traffic to the selected resolver.

The DNS resolver sees the relay as its network source rather than the client's direct address.

The relay does not need to know the readable DNS query.

### Why Use Multiple Relays?

Using independently operated relays distributes trust.

A single relay should not be able to associate the original client address with the complete DNS request.

However, additional relays do not automatically guarantee anonymity. Their ownership, independence, routing and potential correlation must also be considered.

---

## 7. DoH — DNS over HTTPS

DoH transports DNS queries over HTTPS.

It encrypts communication between the client and the DNS endpoint using TLS.

DoH is useful because DNS traffic can use the same general transport infrastructure as HTTPS web traffic.

However, ordinary DoH does not independently hide the client's IP address from the DNS provider.

This is why DoH and ODoH must be distinguished.

### HTTP/3 and DoH

HTTP/3 is a transport option for compatible DoH connections.

It uses QUIC over UDP.

The configuration enables it through:

```toml
http3 = true
```

HTTP/3 is not a separate anonymization protocol and does not replace ODoH.

---

## 8. ODoH — Oblivious DNS over HTTPS

ODoH stands for Oblivious DNS over HTTPS.

It introduces a separation between the relay and the target resolver.

The architecture has two important components.

### ODoH Relay

- Receives the client's network connection.
- Forwards encrypted DNS payloads.
- Should not be able to read the actual DNS question.

### ODoH Target

- Receives the encrypted query.
- Processes the DNS question.
- Does not directly receive the client's original network address through the ODoH protocol.

### ODoH Request Path

```text
Client
  |
  v
ODoH Relay
  |
  v
ODoH Target
  |
  v
DNS Response
```

This separation reduces the amount of information available to an individual provider.

It depends on the relay and target not colluding and on correct protocol implementation.

---

## 9. Combined DNSCrypt + ODoH — Layered DNS Protection

This architecture enables both DNSCrypt and ODoH.

They are complementary technologies rather than interchangeable names for the same protocol.

### Benefits of Combining Them

**Additional Anonymity**

ODoH separates the relay from the target resolver. Anonymized DNSCrypt provides a separate relay-based privacy path for DNSCrypt requests.

**Protocol Diversity**

DNSCrypt and ODoH use different DNS transport mechanisms.

This reduces dependence on one protocol family.

**Improved Resilience**

If a particular resolver or relay becomes unavailable, another compatible configured resolution path may remain available.

This is protocol diversity, not a guarantee of automatic failover in every situation.

**Reduced Dependence on Individual Providers**

Multiple resolver and relay operators distribute trust across different services.

**Layered Protection**

DNSCrypt encryption, ODoH privacy separation, Anonymized DNSCrypt routing and DNSSEC validation address different security properties.

### How the Technologies Differ

| Technology | Primary Function |
|---|---|
| DNSCrypt | Encrypts and authenticates DNS communication. |
| DNSSEC | Validates signed DNS records. |
| DoH | Transports DNS through HTTPS. |
| HTTP/3 | Provides a QUIC-based HTTP transport. |
| Anonymized DNSCrypt | Routes DNSCrypt traffic through anonymizing relays. |
| ODoH | Separates the relay from the DNS target. |
| Nym Mixnet | Adds a separate mixnet transport layer. |

**Important:** `dnscrypt_servers = true` and `odoh_servers = true` make both server types available for selection. They do not mean that every request passes through DNSCrypt and then ODoH consecutively.

---

## 10. DoMix — DNS over Nym Mixnet

DoMix is the Android DNS privacy architecture documented in the XGander-404 repository.

**Project Repository:**

https://github.com/XGander-404/DoMix-DNS-over-Mixnet-

The purpose of DoMix is to transport DNS traffic through the Nym Mixnet instead of sending DNS upstream connections directly over the ordinary network path.

It combines:

- InviZible Pro for system-wide DNS interception.
- DNSCrypt for DNS processing.
- Anonymized DNSCrypt for relay-based DNS privacy.
- ODoH for oblivious DNS resolution.
- Pollux for the local SOCKS5 connection.
- Nym Mixnet for mixnet transport.

### Architecture

```text
Android Applications
        |
        v
InviZible Pro
        |
        v
DNSCrypt
127.0.0.1:5355
        |
        v
Pollux SOCKS5
127.0.0.1:1080
        |
        v
Nym Mixnet
        |
        v
Nym Exit
        |
        v
Anonymized DNSCrypt / ODoH
        |
        v
DNS Resolvers
```

### What Pollux Does

Pollux is the component that makes the Nym transport available through a local SOCKS5 interface.

**Pollux Repository:**

https://github.com/Ch1ffr3punk/Pollux

The project provides a SOCKS5 Nym Mixnet client for supported platforms.

When running, it provides the local endpoint:

```text
127.0.0.1:1080
```

Applications that support SOCKS5 can use this endpoint to send supported traffic through Nym Mixnet.

In this architecture, DNSCrypt uses that endpoint as its upstream proxy.

### Why Pollux Is Necessary

DNSCrypt alone does not provide Nym Mixnet transport.

Pollux acts as the transport bridge between DNSCrypt and the Nym network.

Without Pollux, the configured SOCKS5 endpoint cannot provide the intended DoMix connection.

### Installing Pollux

Official repository:

https://github.com/Ch1ffr3punk/Pollux

The repository README documents installation instructions and available releases.

Before using a release, verify that the binary corresponds to the intended version and platform.

### DoMix and DoTor Together

These components have separate responsibilities:

- DoTor optionally protects Pollux's initial connections to Nym infrastructure.
- Pollux establishes the local SOCKS5 interface.
- DNSCrypt forwards supported upstream connections through Pollux.
- Nym Mixnet transports the traffic.
- The configured DNS relays and resolvers process the DNS request.

Tor is not the same as Nym Mixnet, and the two networks are not interchangeable.

---

## 11. Startup Sequence

The intended initialization order is:

1. Start Tor if using the optional DoTor startup protection.
2. Verify the local Tor SOCKS5 endpoint at `127.0.0.1:9050`.
3. Start Pollux, optionally through Tor.
4. Verify Pollux's local SOCKS5 endpoint at `127.0.0.1:1080`.
5. Start DNSCrypt with the supplied configuration.
6. Configure InviZible Pro to forward system DNS requests to `127.0.0.1:5355`.
7. Verify that applications are using the intended system DNS path.

### Android Compatibility Considerations

- InviZible Pro remains responsible for system VPN routing.
- Pollux must have a working network connection to Nym.
- A VPN routing loop must be avoided.
- Applications must not bypass the configured DNS resolver.
- Browser-level Secure DNS can create a separate DNS path.
- Android Private DNS settings can interfere with the intended DNS path.

The DoMix repository also describes excluding Termux from InviZible Pro's VPN routing to prevent Pollux's initial gateway connections from looping back through the local VPN.

---

## 12. Important Compatibility and Privacy Limitations

1. The DNSCrypt configuration must match the actual dnscrypt-proxy version bundled with InviZible Pro.
2. The explicitly listed resolver names must exist in the downloaded resolver sources.
3. The configured anonymizing relays must exist and support the required protocol.
4. The source URLs must point to actual resolver-list files.
5. `force_tcp = true` and `http3 = true` need compatibility testing because HTTP/3 uses UDP.
6. Explicitly listed `server_names` are not automatically filtered by the `require_*` selection filters.
7. DNSSEC support must be verified for the selected resolvers.
8. DNS query logs are enabled in this configuration.
9. Bootstrap DNS requests must be considered separately from proxied upstream connections.
10. Enabling ODoH does not automatically route all DNSCrypt requests through ODoH.
11. Mixnet transport introduces additional latency, particularly for uncached DNS requests.
12. Local DNS caching can reduce repeated requests but does not remove the privacy implications of locally stored logs.

The configuration describes an intended architecture. Actual operation and anonymity must be verified on the target device.

---

## 13. Project References

**DoMix — DNS over Nym Mixnet**

https://github.com/XGander-404/DoMix-DNS-over-Mixnet-

**Pollux — Nym SOCKS5 Client**

https://github.com/Ch1ffr3punk/Pollux

**InviZible Pro**

https://github.com/XGander-404/InviZible-Pro-Fine-Tuning

**DNSCrypt**

https://dnscrypt.info/

**DNSCrypt Configuration Documentation**

https://github.com/DNSCrypt/dnscrypt-proxy

**ODoH Specification — RFC 9230**

https://datatracker.ietf.org/doc/html/rfc9230

**DNSSEC**

https://www.cloudflare.com/learning/dns/dnssec/

**Nym Mixnet**

https://nym.com/

---

## Conclusion

The architecture combines multiple independent privacy technologies into one Android DNS processing system.

DoTor provides optional protection for initial network connections.

DNSCrypt provides encrypted DNS communication, configurable DNS security policies, caching and relay routing.

Anonymized DNSCrypt separates the client's network identity from the destination resolver through anonymizing relays.

DoH and HTTP/3 provide additional DNS transport options.

ODoH separates the relay from the target DNS resolver.

DoMix connects the DNS processing layer to Nym Mixnet through Pollux's local SOCKS5 endpoint.

Together, these technologies provide protocol diversity, additional privacy layers and alternative DNS resolution paths without requiring root access.

The goal is not simply encrypted DNS, but a layered DNS privacy architecture in which transport, DNS resolution, relay routing and validation have separate responsibilities.

## I2P Configuration — Tier 1: Maximum Anonymity (Paranoid)

This profile configures the I2P router for privacy-focused operation. It separates the main router configuration from individual tunnel definitions and provides local HTTP and SOCKS proxy interfaces.

### 1. Configuration Overview

I2P is a decentralized anonymous network designed primarily for communication between services inside its own network. It uses encrypted tunnels and distributed routing to protect communication between participants.

This profile includes:
- I2P router configuration.
- NTCP2 transport.
- Local HTTP and SOCKS proxy interfaces.
- Reseed signature verification.
- Address book subscriptions.
- Separate client tunnel definitions.
- Optional integration with external SOCKS5 proxies.

### 2. Configuration Files

The setup uses two independent configuration files:

| File | Description |
|---|---|
| `i2pd.conf` | Main router settings, transports, proxy interfaces, cryptography, and network parameters. |
| `tunnels.conf` | Individual client and server tunnel definitions. |

The main configuration references the tunnel file using:

```ini
tunconf = /data/user/0/pan.alexander.tordnscrypt/app_data/i2pd/tunnels.conf
```

### 3. Main Router Configuration — `i2pd.conf`

```ini
## Configuration file for a typical i2pd user
## See https://i2pd.readthedocs.org/en/latest/configuration.html
## for more options you can use in this file.
tunconf = /data/user/0/pan.alexander.tordnscrypt/app_data/i2pd/tunnels.conf
log = file
logfile = /data/user/0/pan.alexander.tordnscrypt/logs/i2pd.log
loglevel = info
daemon = false
#host = 127.0.0.1
#port = 4567
ipv4 = true
ipv6 = true
notransit = false
floodfill = false
bandwidth = X
share = 100
nat = true
[ntcp2]
enabled = true
published = true
#proxy = http://127.0.0.1:8118
[ssu2]
enabled = false
published = true
[http]
enabled = true
address = 127.0.0.1
port = 7070
#auth = true
#user = i2pd
#pass = changeme
[httpproxy]
enabled = true
address = 127.0.0.1
port = 4444
inbound.length = 1
inbound.quantity = 5
outbound.length = 1
outbound.quantity = 5
signaturetype = 7
i2cp.leaseSetType = 3
i2cp.leaseSetEncType = 0,4
keys = proxy-keys.dat
addresshelper = true
outproxy = http://false.i2p
[socksproxy]
enabled = true
address = 127.0.0.1
port = 4447
keys = socks-proxy-keys.dat
outproxy.enabled = true
outproxy = 127.0.0.1
outproxyport = 1111
[sam]
enabled = false
address = 127.0.0.1
port = 7656
[precomputation]
elgamal = true
[upnp]
enabled = false
[reseed]
verify = true
## Path to local reseed data file (.su3) for manual reseeding
# file = /path/to/i2pseeds.su3
## or HTTPS URL to reseed from
# file = https://legit-website.com/i2pseeds.su3
## Path to local ZIP file or HTTPS URL for reseeding
# zipfile = /path/to/netDb.zip
## If you run i2pd behind a proxy server, set proxy server for reseeding here
## Should be http://address:port or socks://address:port
# proxy = http://127.0.0.1:8118
## Minimum number of known routers, below which i2pd triggers reseeding. 25 by default
#threshold = 25
[limits]
transittunnels = 10
openfiles = 4096
coresize = 0
[persist]
profiles = false
[nettime]
enabled = true
#ntpservers = server.pool.ntp.org
#ntpsyncinterval = 72
[addressbook]
defaulturl = http://shx5vqsw7usdaunyzr2qmes2fq37oumybpudrd4jjj4e4vk4uusa.b32.i2p/hosts.txt
subscriptions = http://stats.i2p/cgi-bin/newhosts.txt,  http://i2p-projekt.i2p/hosts.txt, http://notbob.i2p/hosts-all.txt, http://rus.i2p/hosts.txt
```

### 4. Tunnel Configuration — `tunnels.conf`

```ini
#[IRC-IRC2P]
#type = client
#address = 127.0.0.1
#port = 6668
#destination = irc.postman.i2p
#destinationport = 6667
#keys = irc-keys.dat

#[IRC-ILITA]
#type = client
#address = 127.0.0.1
#port = 6669
#destination = irc.ilita.i2p
#destinationport = 6667
#keys = irc-keys.dat

#[SMTP]
#type = client
#address = 127.0.0.1
#port = 7659
#destination = smtp.postman.i2p
#destinationport = 25
#keys = smtp-keys.dat

#[POP3]
#type = client
#address = 127.0.0.1
#port = 7660
#destination = pop.postman.i2p
#destinationport = 110
#keys = pop-keys.dat

# see more examples at https://i2pd.readthedocs.io/en/latest/user-guide/tunnels/
```

### 5. Main Configuration Parameters

#### General Router Settings

| Parameter | Description |
|---|---|
| `tunconf` | Path to the separate tunnel configuration file. |
| `log` | Selects file-based logging. |
| `logfile` | Defines the log file location. |
| `loglevel` | Sets the logging verbosity. |
| `daemon` | Controls background daemon operation. |
| `ipv4` | Enables IPv4 connectivity. |
| `ipv6` | Enables IPv6 connectivity. |
| `notransit` | Controls participation in transit tunnels. |
| `floodfill` | Controls Floodfill participation. |
| `bandwidth` | Sets the router bandwidth class. |
| `share` | Sets the percentage of configured bandwidth available for transit traffic. |
| `nat` | Enables NAT-related router behavior. |

#### NTCP2

| Parameter | Description |
|---|---|
| `enabled` | Enables NTCP2 transport. |
| `published` | Controls publication of the NTCP2 address. |
| `proxy` | Optional transport proxy setting; commented out in this configuration. |

#### SSU2

| Parameter | Description |
|---|---|
| `enabled` | Enables or disables SSU2 transport. |
| `published` | Controls publication of the SSU2 address. |

SSU2 is disabled in this profile.

#### HTTP Console

| Parameter | Description |
|---|---|
| `enabled` | Enables the local web console. |
| `address` | Sets the listening address. |
| `port` | Sets the console port. |

The console listens on `127.0.0.1:7070`.

#### HTTP Proxy

| Parameter | Description |
|---|---|
| `enabled` | Enables the HTTP proxy. |
| `address` | Sets the listening address. |
| `port` | Sets the proxy port. |
| `inbound.length` | Sets the inbound tunnel length. |
| `inbound.quantity` | Sets the number of inbound tunnels. |
| `outbound.length` | Sets the outbound tunnel length. |
| `outbound.quantity` | Sets the number of outbound tunnels. |
| `signaturetype` | Selects the destination signature type. |
| `i2cp.leaseSetType` | Defines the LeaseSet type. |
| `i2cp.leaseSetEncType` | Defines supported LeaseSet encryption types. |
| `keys` | Specifies the destination key file. |
| `addresshelper` | Enables Address Helper functionality. |
| `outproxy` | Specifies the HTTP outproxy destination. |

The local HTTP proxy listens on `127.0.0.1:4444`.

#### SOCKS Proxy

| Parameter | Description |
|---|---|
| `enabled` | Enables the SOCKS proxy. |
| `address` | Sets the listening address. |
| `port` | Sets the SOCKS proxy port. |
| `keys` | Specifies the destination key file. |
| `outproxy.enabled` | Enables SOCKS outproxy functionality. |
| `outproxy` | Specifies the external proxy address. |
| `outproxyport` | Specifies the external proxy port. |

The local SOCKS proxy listens on `127.0.0.1:4447`.

The configured outproxy endpoint is `127.0.0.1:1111`. It must correspond to an actual compatible proxy service.

#### SAM Interface

SAM is disabled. It can be used by external applications to communicate with I2P through the SAM API.

#### Cryptographic Settings

| Parameter | Description |
|---|---|
| `elgamal` | Enables ElGamal precomputation. |
| `signaturetype = 7` | Selects EdDSA with SHA-512 for the destination signature type. |
| `i2cp.leaseSetEncType = 0,4` | Specifies ElGamal and ECIES-X25519-AEAD encryption types. |
| `i2cp.leaseSetType = 3` | Selects a standard LeaseSet type. |

These settings serve different cryptographic purposes. Signature selection, LeaseSet encryption, and ElGamal precomputation are not interchangeable.

#### Reseed Verification

`verify = true` enables signature verification for signed reseed data.

Reseeding allows the router to obtain initial network database information. Signed `.su3` data provides a mechanism for verifying the authenticity of reseed content.

#### Resource Limits

| Parameter | Description |
|---|---|
| `transittunnels` | Sets the configured transit tunnel limit. |
| `openfiles` | Sets the open file descriptor limit. |
| `coresize` | Sets the core dump size limit. |

#### Persistence and Network Time

| Parameter | Description |
|---|---|
| `profiles` | Controls persistent router profiling data. |
| `nettime.enabled` | Enables I2P network time synchronization. |

#### Address Book

The address book maintains mappings between human-readable `.i2p` hostnames and I2P destinations.

- `defaulturl` specifies the default address book source.
- `subscriptions` specifies additional address book subscriptions.

### 6. Local Proxy Interfaces

| Service | Local Address | Port |
|---|---|---:|
| I2P Web Console | `127.0.0.1` | `7070` |
| I2P HTTP Proxy | `127.0.0.1` | `4444` |
| I2P SOCKS Proxy | `127.0.0.1` | `4447` |
| SAM Interface | `127.0.0.1` | `7656` (disabled) |

All enabled interfaces are bound to localhost rather than exposed directly to the local network.

### 7. Pollux and Nym Mixnet Integration

Project reference: [Pollux — GitHub](https://github.com/Ch1ffr3punk/Pollux)

Pollux provides a local SOCKS5 interface for routing compatible application traffic through the Nym Mixnet.

There are two distinct integration possibilities:

**A. I2P SOCKS Outproxy → Pollux**

```text
Application
    |
    v
I2P SOCKS Proxy
127.0.0.1:4447
    |
    v
Pollux SOCKS5
    |
    v
Nym Mixnet
    |
    v
Nym Requester
    |
    v
External Destination
```

This architecture concerns traffic leaving I2P through an outproxy. The Pollux listener address and port must match the endpoint configured in `i2pd.conf`.

**B. NTCP2 Transport Proxy → Pollux**

```text
I2P Router
    |
    v
NTCP2 Transport
    |
    v
Compatible Proxy
    |
    v
Pollux SOCKS5
    |
    v
Nym Mixnet
    |
    v
I2P Peers
```

This is a separate transport-level routing concept. The `ntcp2.proxy` setting is currently commented out.

SOCKS outproxy routing and NTCP2 transport proxying are independent mechanisms. Configuring one does not automatically configure the other.

SSU2 uses UDP, so compatibility with a TCP-based SOCKS5 proxy must not be assumed.

### 8. Operational Verification

Before treating this profile as operational, verify:

1. The I2P router starts successfully.
2. The router joins the I2P network.
3. The HTTP proxy is reachable at `127.0.0.1:4444`.
4. The SOCKS proxy is reachable at `127.0.0.1:4447`.
5. Internal `.i2p` destinations resolve and load.
6. The configured HTTP outproxy is valid and reachable.
7. The SOCKS outproxy points to a compatible local proxy.
8. NTCP2 transport proxying is tested separately.
9. Reseed signature verification succeeds.
10. The effective application settings match the intended configuration.

### 9. Important Notes

- `i2pd.conf` and `tunnels.conf` are separate files and must not be merged.
- The tunnel examples in `tunnels.conf` are commented out and do not create active tunnels.
- The configured `127.0.0.1:1111` endpoint is not automatically a Pollux endpoint.
- `outproxy = http://false.i2p` must be replaced with a valid HTTP outproxy if external HTTP access is required.
- One-hop tunnel settings in the supplied HTTP proxy configuration should not be described as providing the strongest possible tunnel anonymity.
- Enabling an I2P outproxy does not make all I2P traffic use the public Internet.

### 10. Official References

- [i2pd — Configuration Documentation](https://i2pd.readthedocs.io/en/latest/configuration.html)
- [i2pd — Tunnel Configuration](https://i2pd.readthedocs.io/en/latest/user-guide/tunnels/)
- [i2pd — GitHub Repository](https://github.com/PurpleI2P/i2pd)
- [Pollux — GitHub Repository](https://github.com/Ch1ffr3punk/Pollux)