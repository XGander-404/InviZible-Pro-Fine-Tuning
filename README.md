# InviZible Pro: Zero-Root Hardening & Multi-Layer Routing Architecture

This repository provides a production-grade guide and full configuration presets for routing system-wide Android traffic without Root access using **InviZible Pro** (**Tor**, **I2P**, and **DNSCrypt**).

Actual stable releases and beta builds (Universal APK and `arm64-v8a` builds) are attached directly to the repository's **Releases** section for easy offline or censorship-resistant deployment, along with direct links to all official project sources below.

---

## Before You Start: Do You Actually Need I2P?

Before enabling every module at once, clarify your threat model and actual use cases. **I2P (Invisible Internet Project)** is a closed, garlic-routed peer-to-peer overlay network. 

You actually need **I2P** if you plan to:
* Access hidden `.i2p` services (eepsites), forums, mirrors, and decentralized darknet communities.
* Use anonymous, censorship-resistant internal services (such as `postman.i2p` mail, `irc.ilita.i2p` / `irc.postman.i2p` IRC servers, or decentralized trackers).
* Host hidden peer-to-peer services without exposing an IP address.

**What I2P is NOT:**
I2P is **not** a general-purpose clearnet proxy (especially when properly hardened with `outproxy` disabled to prevent metadata leaks). Leaving `i2pd` running 24/7 as a "background anonymity booster" for regular web browsing or messengers will **not** anonymize your clearnet traffic—it will only generate continuous background NetDb chatter, consume bandwidth, and drain your battery. Enable I2P on demand when entering the `.i2p` network.

---

## Repository Structure & Configuration Tiers

For each core module (**Tor**, **I2P**, and **DNSCrypt**), this repository includes three complete, ready-to-deploy configuration profiles tailored to different operational needs:

1. **Tier 1: Maximum Anonymity (Paranoid / Metadata Resistance)**
   * **Priority:** Cryptographic isolation, multi-hop routing, strict non-14-Eyes jurisdiction enforcement, full connection padding, zero disk logging, and strict anti-leak hardening—regardless of latency, throughput, or battery drain.
2. **Tier 2: Balanced (Daily Driver)**
   * **Priority:** Optimal trade-off between strong metadata protection, stable connection speeds, and reasonable battery consumption for everyday mobile usage.
3. **Tier 3: Performance & Battery Efficiency**
   * **Priority:** Minimum latency, low CPU/radio wakeups, and minimal battery impact while maintaining encrypted DNS and basic IP masking.

---

## Related Projects

* **[DoMix (OS-Level DNS over Nym Mixnet)](https://github.com)** — Zero-Root Android architecture tunneling `dnscrypt-proxy` (ODoH / Anonymized DNSCrypt) through a 5-hop Nym Mixnet (`Pollux`).

---

## Official InviZible Pro Sources

* **Official GitHub Repository:** https://github.com/Gedsh/InviZible
* **Official Telegram Channel (EN):** https://t.me/InviZiblePro
* **Official Telegram Channel (RU):** https://t.me/InviZibleProRus