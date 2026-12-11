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

## DNScrypt

## 1. DoTor — DNS over Tor

DoTor is the first stage of the network startup sequence. Its purpose is to establish DNS resolution through the Tor network before the remaining DNS protection components start.

Tor configuration:
- `TransPort 9040`
- `DNSPort 127.0.0.1:5400`
- `SOCKSPort 127.0.0.1:9050`
- `ClientOnly 1`
- `AvoidDiskWrites 1`
- `AutomapHostsOnResolve 1`

Tor must be running before DNSCrypt and the DoMix transport are initialized.

## 2. DNSCrypt — encrypted DNS resolution

DNSCrypt provides encrypted and authenticated communication between the client and DNS resolvers. It protects DNS requests from being read or modified by parties observing the connection between the client and the resolver.

The configuration below preserves the original structure and parameter values. Only the requested SOCKS5 endpoint and HTTP/3 setting are changed.

### DNSCrypt configuration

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