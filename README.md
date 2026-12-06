# DNS Infrastructure Lab
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-orange.svg)](https://creativecommons.org/licenses/by/4.0/)

Linear training for [CyberRangeCZ Platform](https://docs.platform.cyberrange.cz/), adapted from the **SEED Labs DNS Infrastructure Lab** (building a miniature but complete DNS system: root, TLD, domain nameservers, recursive resolvers, forward and reverse lookup).

## Game Levels Summary
Seven hosts, each running plain BIND9, built from the bottom up exactly as the PDF describes:
- configure the `example.com` domain nameserver (`ns-edu-example`) and add a graded A record
- discover your personalized domain label and configure it from scratch (`ns-custom`, an otherwise empty nameserver)
- register both domains with the `com`/`edu` TLD nameservers (`tld-com-a`/`tld-com-b` master+slave, `ns-edu-example`'s `edu.` role), and observe that TLDs are non-recursive
- register both TLDs (and the reverse zone) with the root nameservers (`root-a`/`root-b`), kept in sync by hand
- confirm end-to-end resolution through a recursive resolver (`resolver`), then break and restore its root hints to see `SERVFAIL`
- configure the client's `/etc/resolv.conf` and resolve without an explicit `@ip`
- build the reverse-lookup delegation chain and resolve an IP back to a hostname with `dig -x`

Scored **20/20 points**, hint penalties between **0.5 and 1 point** per hint. See `game_design.md` for the full point breakdown.

## Topology summary
|Host|IP|Role|
|-|-|-|
|root-a|10.10.0.2|Root nameserver (master)|
|root-b|10.10.0.3|Root nameserver (master, kept manually in sync with root-a)|
|tld-com-a|10.10.0.4|`com.` TLD nameserver (master) + `in-addr.arpa.` delegation point|
|tld-com-b|10.10.0.5|`com.` TLD nameserver (slave of tld-com-a)|
|ns-edu-example|10.10.0.6|`edu.` TLD master + `example.com.` nameserver + `9.10.10.in-addr.arpa.` reverse zone (merged onto one VM - see note below)|
|ns-custom|10.10.0.7|Empty nameserver, student builds `<label>.edu` here|
|resolver|10.10.0.8|Recursive resolver ("Global DNS")|
|client|10.10.0.9|User machine, resolver deliberately unconfigured|
|router|10.10.0.1|Connects the single `dns-lan` network to the WAN|

All seven hosts and the router sit on one routed LAN (`10.10.0.0/24`), unlike the original SEED Internet Emulator topology (a full multi-AS/BGP simulation) - DNS zone configuration and delegation work identically either way, and a single LAN is far simpler to deploy and debug on a cloud backend. See `INSTRUCTOR_NOTES.md` for the full reasoning.

**Why only seven hosts, not the original ten.** An earlier version of this lab used ten separate nameserver VMs (one per role, as the PDF's container-per-role design suggests) plus the router - 11 VMs in total, on top of whatever the platform's own management VM needs. On a real deployment this hit an OpenStack quota/capacity limit partway through (several instances went to `ERROR` while others succeeded). `ns-edu-example` now hosts both the `edu.` TLD and the `example.com.` domain (+ its reverse zone), and there is a single `resolver` instead of two - see `INSTRUCTOR_NOTES.md` section 7 for exactly why this is safe to do without changing what the lab teaches.

## Before you deploy this sandbox

1. **Every host uses the same generic `debian-12-x86_64` image.** This lab needs nothing but the `bind9` package (installed by Ansible) - there is no reason to depend on an image called `seed`, unlike the previous TCP/IP and sniffing/spoofing labs which needed Scapy. If your catalog names this image differently, update every `base_box.image` entry in `topology.yml`.
2. **`m1.medium` flavor**, same caveat as the previous labs - swap it in `topology.yml` if your OpenStack/cloud backend uses a different flavor name.
3. **Attach the PDF.** The SEED Labs `DNS_Infrastructure.pdf` handout is referenced throughout the level text (task numbers) but is not embedded in `training.json`. Upload it as an attachment on the `Introduction` level through the CyberRangeCZ admin UI after import.
4. **Per-sandbox personalization and flags (APG, `variables.yml`).** `example_flag_octet`, `custom_domain_label` and `custom_flag_octet` are generated fresh per sandbox - see `INSTRUCTOR_NOTES.md` for exactly how each one is used and why.
5. **systemd-resolved is disabled on `client` only.** Debian 12 normally manages `/etc/resolv.conf` through `systemd-resolved`, which would silently undo a student's manual edit - the `client` role stops that service and replaces `/etc/resolv.conf` with a plain file. No other host runs a stub resolver, so this doesn't affect the nameservers/resolvers themselves.
6. **This has not been deployed/tested on an actual CyberRangeCZ Platform instance.** It was authored directly from the attached PDF and from the pattern of the previous (tested-via-dry-run) TCP/IP Attack Lab conversion in this same series. Please dry-run the Ansible provisioning and walk through every level yourself before assigning it - in particular, confirm `bind9` actually starts cleanly on your exact `debian-12-x86_64` image and that zone transfer (`tld-com-a` -> `tld-com-b`) completes within the few seconds the "Configure the TLD Servers" level's own test assumes.
7. **No attack techniques anywhere in this lab.** Unlike the TCP/IP and sniffing/spoofing labs in this series, this one is pure configuration - there is no IP spoofing, no packet capture, and therefore none of the OpenStack/Neutron anti-spoofing workarounds those labs needed. Every host only ever talks to its own real IP address.

## License

This repository uses a dual licensing approach:

* The code (Ansible and custom code) is licensed under the terms of the MIT License (https://opensource.org/license/mit).
* The game design is licensed under a Creative Commons Attribution 4.0 International License (CC BY 4.0).

**Attribution:**

DNS infrastructure and tasks adapted from the **SEED Labs DNS Infrastructure Lab**, Copyright (c) 2021 Wenliang Du, licensed under CC BY-NC-SA 4.0 for non-commercial educational purposes.
