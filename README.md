# Firewall migration notes

Field notes from cross-vendor firewall migrations — Cisco ASA, Cisco FTD, Palo Alto PAN-OS, Fortinet FortiGate, Check Point.

Not documentation. Documentation tells you how a platform works. These are notes on the places where two platforms disagree, which is where migrations actually break — and no vendor writes about that, because no vendor writes about the other vendor.

Each note is a thing that cost someone a cut-over window.

## Notes

| Note | Platforms | The short version |
|---|---|---|
| [Central NAT on FortiGate](fortigate-central-nat.md) | FortiGate ← ASA / PAN-OS | The mode has to be chosen before the policy set is built, and the policy destination address means something different in each mode |

## Longer guides

Full walk-throughs for a whole migration direction: the concept mapping, the traps, and the order to work in.

- [Cisco ASA to Palo Alto](https://nizartuanku.github.io/cisco-asa-to-palo-alto.html) — security levels, twice NAT, App-ID
- [Cisco ASA to FortiGate](https://nizartuanku.github.io/cisco-asa-to-fortigate.html) — the egress interface an ACL never states, central NAT first
- [FortiGate to Palo Alto](https://nizartuanku.github.io/fortigate-to-palo-alto.html) — intrazone traffic allowed by default, the NAT destination that flips
- [After Expedition](https://nizartuanku.github.io/expedition-alternative.html) — what each vendor migration tool can and cannot do

## Planned

- ASA implicit permit: what a higher security level allowed that was never written as a rule, and why PAN-OS and FortiGate deny it
- PAN-OS security rules: pre-NAT address, post-NAT zone — the one that is wrong in both directions
- Multi-context ASA to VDOM: what does not survive consolidation
- Reconciling a translated policy against a live traffic sample before cut-over

## Corrections

Behaviour moves between major versions, and I have not tested every platform at every release. If your experience differs from a note, open an issue — a correction is more useful to the next person than the note was.

Verify against your own lab before your change window. The cost of being wrong in this territory is not a config error; it is a cut-over that half works.

## Licence

CC BY 4.0 — use, adapt, translate, quote. Attribution appreciated, not enforced.
