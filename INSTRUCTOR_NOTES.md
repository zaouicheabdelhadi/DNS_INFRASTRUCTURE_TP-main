# Instructor notes

This lab adapts the **SEED Labs DNS Infrastructure Lab** (Wenliang Du) for CyberRangeCZ,
following the same conventions established by the TCP/IP Attack Lab conversion earlier in
this series (per-sandbox APG flags, a single flat LAN instead of the original's complex
network, no student-visible SEED-container-specific commands).

## 1. The original lab's topology does not map onto CyberRangeCZ directly

The SEED Labs DNS Infrastructure Lab runs inside the **SEED Internet Emulator**: a
from-scratch simulation of multiple Autonomous Systems connected by BGP routers and
Internet Exchanges, where each nameserver is one container inside one AS. That whole
apparatus exists to teach *inter-domain routing*, which is a different lab's subject - for
*this* lab, only reachability between the ten nameservers/resolvers/client matters, not how
realistically they are routed. So this conversion keeps every nameserver role the original
PDF describes, but puts all ten hosts (plus one router) on a single flat
`10.10.0.0/24` LAN (`topology.yml`) instead of rebuilding the AS/BGP mesh. Every BIND
configuration task (zone files, delegation, recursion) works identically either way - you
are not skipping any DNS-specific learning objective, only the networking-emulator
scaffolding that the SEED Internet Emulator provides which CyberRangeCZ's `topology.yml`
format has no equivalent for in the first place.

## 2. Image choice: plain `debian-12-x86_64` everywhere, not `seed`

The previous two labs in this series (TCP/IP Attack Lab, Sniffing/Spoofing) needed Scapy
and other SEED-specific attacker tooling, so they assumed an image literally called `seed`
exists in your catalog. This lab needs nothing beyond the `bind9`/`bind9utils`/
`bind9-dnsutils` Debian packages, which Ansible installs itself - there is no reason to
depend on a `seed` image here at all. Every host and the router use
`debian-12-x86_64` (the same image name the router already used in the previous labs,
so it is presumably already confirmed to exist in your catalog). If it does not, this is a
single find-and-replace in `topology.yml`.

## 3. Real Debian paths, not the SEED container's paths

The PDF's containers use `/etc/bind/named.conf.zones` and `service named restart` -
both are specific to the pre-built SEED container images, not standard Debian. On a real
`debian-12-x86_64` Ansible target, the equivalent, standard files/commands are
`/etc/bind/named.conf.local` and `sudo systemctl restart bind9`, which is what every
level's text and every role in this repository actually uses. Do not "correct" the level
text to match the PDF's paths - they would not work on this platform.

## 4. Why some flags are per-sandbox (APG) and others are fixed

Exactly like the TCP/IP Attack Lab's `variables.yml`, three values are generated fresh per
sandbox (`example_flag_octet`, `custom_domain_label`, `custom_flag_octet`) and dropped
into plain, readable files on the one host that needs each (`/root/flag1_required_ip.txt`
and `/root/flag2_required_ip.txt` give the exact IP the student must configure; `/root/
your_domain_label.txt` gives the personalized domain label). There is no privilege
boundary to cross here (unlike the TCP/IP lab's hidden hijack secret) - this is a
configuration lab, not an attack lab - so the files are simply world-readable by the
logged-in `seed`/`root` account; the point of randomizing them is only to stop a public
copy of this repository, or one student's answers, from giving away a fixed value that
works for every sandbox.

The other five training levels (TLD, Root, Local Resolver, Reverse Lookup, and - by
reusing `example_flag_octet` - the Client level) use **fixed** answers (`"0"`, `"2"`,
`"SERVFAIL"`, `"flag1.example.com."`) precisely because what they test is a conceptual,
deterministic property of a correctly-built DNS tree (how many NS records a non-recursive
delegation returns; what a resolver reports when it cannot reach any root server; what
hostname a PTR record resolves to) rather than a secret value - these are not
sandbox-specific secrets, matching the same design choice the TCP/IP Attack Lab made for
its own non-secret levels (e.g. "the SSH port is the well-known 22").

## 5. Zone-transfer timing (com. master -> slave)

`tld-com-b` is configured as a slave of `tld-com-a` with `notify yes;` on the master side,
so a zone transfer should happen within a second or two of the student restarting bind9 on
`tld-com-a`. If your network backend adds enough latency that this is unreliable, either
raise the level's expected wait in its text, or add an explicit `rndc retransfer com` step
to the level - this has not been verified against a live CyberRangeCZ sandbox.

## 6. `client`'s `/etc/resolv.conf` and systemd-resolved

A plain `debian-12-x86_64` image manages `/etc/resolv.conf` through `systemd-resolved` by
default (a symlink to a stub file, which would overwrite anything a student types into
`/etc/resolv.conf` directly). `roles/client/tasks/main.yml` stops and disables
`systemd-resolved` and replaces the symlink with a plain, directly-editable file before the
student ever logs in, so the "Configure the Client" level behaves exactly like the
original lab's plain container. This only touches `client` - none of the nameservers or
resolvers run `systemd-resolved`'s stub (they are authoritative/resolving BIND9 servers,
not clients), so this does not affect them.

## 7. Consolidated from ten nameserver VMs to seven (OpenStack quota)

The first version of this conversion kept the PDF's one-VM-per-role design exactly: ten
nameserver hosts (`root-a`, `root-b`, `tld-com-a`, `tld-com-b`, `tld-edu`, `ns-example`,
`ns-custom`, `resolver-1`, `resolver-2`, `client`) plus the router - 11 VMs. On a real
deployment attempt, several instances (`root-a`, `root-b`, `tld-edu`, `ns-example`,
`resolver-2`, `client`, `router`) came back in OpenStack's `ERROR` state while others
(`tld-com-a`, `tld-com-b`, `ns-custom`, `resolver-1`) succeeded - the classic symptom of an
OpenStack project quota (instances, vCPUs or RAM) being exhausted partway through a batch
of `openstack_compute_instance_v2` creates, not a problem with the Terraform/OpenTofu plan
or the Ansible content itself (the failure happens before Ansible ever runs).

Two options exist to work around a tight quota: give one VM several IP addresses (so it
can answer as several "nameservers"), or run several *unrelated* zones on one VM/one IP.
**Only the second is safe on this platform.** The first was tried and rejected: this same
platform enforces Neutron port security (anti-spoofing) on every VM - a VM's port only
accepts traffic for the one IP address Neutron actually assigned it, so a second,
OS-level-only IP added via `ip addr add` would have its packets silently dropped, exactly
like the IP-spoofing problem documented for the earlier TCP/IP Attack Lab conversion in
this series. Declaring a second `net_mappings` entry for the same host in `topology.yml`
might work (a real second Neutron port, not a spoofed address), but this has not been
verified to be supported by this platform's `topology.yml` schema, so it was not relied on.

Consolidating multiple *unrelated* zones onto one BIND9 instance has no such risk: BIND
decides which zone answers a query purely by matching the queried name against its most
specific loaded zone, never by which local address the query arrived on. So `ns-edu-example`
(10.10.0.6) safely declares all three of `edu.`, `example.com.` and
`9.10.10.in-addr.arpa.` in one `named.conf.local`, and answers each exactly as if they
were three separate machines.

What could **not** be merged, and why:
* `root-a`/`root-b` stay two separate VMs - collapsing them would defeat the specific
  lesson of "Task 3" (two root servers kept manually in sync, with the serial-number
  discipline that implies).
* `tld-com-a`/`tld-com-b` stay two separate VMs - they are a master/slave pair for the
  **same** zone name (`com.`), and BIND cannot declare one zone as both master and slave
  in a single instance. The zone-transfer (AXFR) demonstration genuinely needs two hosts.
* The two "Global DNS" resolvers were reduced to one (`resolver`). This is the one pure
  simplification with no technical constraint behind it - the PDF's own redundancy here is
  a nice-to-have, not something any level's flag depends on. If your quota comfortably
  allows an 11th/12th VM, restoring a second `resolver-2` (identical role, config, a second
  `net_mappings` entry) is a safe, independent addition - it does not require touching
  anything else in this repository.

If your quota is tight enough that even seven hosts + router is a problem, the next cuts
in order of least to most pedagogically costly would be: merge `ns-custom` into the
`ns-edu-example` VM (second IP or second zone-set on the same IP - the latter is safe by
the same reasoning as above, since `ns-custom`'s zone name is student-chosen and never
collides with `edu.`/`example.com.`), then consider dropping one root server (loses the
"two roots kept in sync" lesson entirely, so only as a last resort).

## Still worth testing before assigning

As with the previous labs in this series: this has not been run against a live
CyberRangeCZ sandbox. In particular, walk through every level yourself and pay attention
to:
* Whether `bind9` actually installs and starts cleanly on your exact `debian-12-x86_64`
  image without any extra steps (AppArmor profiles on some Debian derivatives can
  interfere with BIND reading files outside its default directories - all zone files here
  live under `/etc/bind/zones/`, which the default AppArmor profile for `named` already
  allows, but confirm this on your actual image).
* That `dig`'s exact phrasing of `;; ANSWER SECTION:` / `status: SERVFAIL` matches across
  whatever `bind9-dnsutils` version your image installs (these have been stable across
  BIND9 releases for a very long time, but worth a quick check).
* The "Configure the TLD Servers" level's zone-transfer timing (see point 5 above).
