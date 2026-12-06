# Game design / scoring breakdown

Total: **20.0 / 20 points**, across 8 graded `TRAINING_LEVEL`s (plus an `INFO_LEVEL`
introduction and an `ACCESS_LEVEL`). Hint penalties are between 0.5 and 1 point, and no
level has a hint penalty that could exceed its own `max_score`.

| # | Level | max_score | Flag type | Hints (penalty) |
|---|---|---|---|---|
| 2 | Configure the Domain Nameserver (example.com) | 3.0 | APG (`example_flag_octet`) | 0.5, 1 |
| 3 | Find Your Personalized Domain | 1.5 | APG (`custom_domain_label`) | 0.5 |
| 4 | Configure Your Personalized Domain | 3.0 | APG (`custom_flag_octet`) | 0.5, 1 |
| 5 | Configure the TLD Servers | 2.5 | Fixed (`"0"`) | 0.5, 1 |
| 6 | Configure the Root Servers | 2.5 | Fixed (`"2"`) | 0.5, 1 |
| 7 | Configure the Local DNS Resolver | 2.5 | Fixed (`"SERVFAIL"`) | 0.5, 1 |
| 8 | Configure the Client | 2.5 | APG (reuses `example_flag_octet`) | 0.5, 1 |
| 9 | Reverse DNS Lookup | 2.5 | Fixed (`"flag1.example.com."`) | 0.5, 1 |
| | **Total** | **20.0** | | |

## Design rationale

* **Weighting.** The two "configure a zone from scratch" levels (2 and 4) are worth the
  most (3.0 each) because they require writing an entire, syntactically correct BIND zone
  file unaided - every other level either edits an existing file (uncommenting prepared
  lines) or only requires running a command and reading its output.
* **Why `custom_domain_label` (level 3) is worth so little (1.5).** It is a pure
  discovery step (read one file), not a configuration task - it exists only so level 4 has
  a personalized value to work with, exactly mirroring how the TCP/IP Attack Lab's "Mapping
  the LAN" (port discovery) fed into later levels.
* **Level 8 reuses level 2's flag on purpose.** It is not testing a new fact - it is
  confirming that the entire chain built across levels 2, 5, 6 and 7 actually resolves
  end-to-end from a client with no `@ip` override, which is the whole point of Task 5 in
  the original PDF ("Testing the entire DNS Infrastructure"). The TCP/IP Attack Lab reused
  `telnet_port` the same way between its "Mapping the LAN" and "TCP RST Attack - telnet"
  levels.
* **Fixed (non-variant) flags for levels 5, 6, 7 and 9.** These test a conceptual,
  deterministic property of a correctly-built DNS tree rather than a sandbox-specific
  secret - see `INSTRUCTOR_NOTES.md` section 4 for the full reasoning.
