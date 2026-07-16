# ICS Security Assessment - Simulated Chemical Plant

**Assessor:** Smijal Mathew Thomas
**Environment:** Isolated GRFICS virtual ICS (chemical plant), VirtualBox
**Scope:** DMZ (`192.168.90.0/24`) and OT/plant-floor (`192.168.95.0/24`) networks, pfSense boundary, HMI-to-PLC Modbus path
**Method:** Authorized, hands-on testing in a closed lab: host discovery, Layer 2 adversary-in-the-middle, and Modbus TCP protocol analysis
**Frameworks referenced:** MITRE ATT&CK for ICS, ISA/IEC 62443, Purdue reference model, CISA ICS defense-in-depth

> The severity ratings, timelines, and costs below are written as if this were a
> small production plant, so the report reads like a real engagement. They are
> illustrative planning figures for a reference-sized site, not lab measurements.

## Executive summary

I assessed a simulated chemical plant that mirrors how many real OT sites are still
built: a segmented network with an operator HMI in the DMZ reaching across a
firewall to a PLC on the plant floor, all speaking Modbus TCP. Using only standard
techniques and no exploits, I moved from a DMZ foothold to full visibility of live
control traffic. The root cause is not a single bug. It is the combination of an
unauthenticated, unencrypted control protocol with network controls that were not
tuned to contain it.

The two issues that carry real process risk are the plaintext Modbus path and the
permissive DMZ-to-ICS rule that lets the DMZ reach the PLC. Fixing those two removes
the path from a compromised DMZ host to plant manipulation. The remaining items
lower the likelihood and shorten the detection time of an attack.

## Findings at a glance

| ID | Finding | Severity | ATT&CK for ICS |
| --- | --- | --- | --- |
| H-1 | Plaintext Modbus TCP on the HMI-to-PLC path | High | T0842, T0801 |
| H-2 | Permissive DMZ-to-ICS access to the PLC | High | T0866, T0855 |
| M-1 | Layer 2 exposed to ARP spoofing | Medium | T0830 |
| M-2 | No ICS-aware monitoring or alerting | Medium | Detection gap |
| L-1 | Systems and services trivially discoverable | Low | T0846, T0841 |
| L-2 | No baseline hardening or patch plan | Low | T0812 |

## High-risk findings

### H-1 - Plaintext Modbus TCP communication

**Observation.** During Layer 2 interception I captured the full HMI-to-PLC session
in clear text. Function codes, register addresses, and values were all readable, and
Read Coils showed bit 40 = 0, confirming the plant was running.

**Why it matters.** Modbus TCP provides no confidentiality and no message integrity.
Any host that can see the traffic reads the exact process state, and because nothing
binds a response to its request beyond an unprotected transaction ID, an on-path
attacker can also alter values in transit. In a real plant this is the
reconnaissance that precedes a targeted, physics-aware attack.

**Recommendation.** Where the field devices support it, move to Modbus TCP Security
(Modbus over TLS) with certificate-based authentication between trusted endpoints.
Where they do not, carry the traffic inside an IPsec or VPN tunnel so a capture is
useless. Maps to ATT&CK mitigation M0802 (Communication Authenticity).

**Illustrative timeline:** ~3 weeks.

### H-2 - Overly permissive DMZ-to-ICS communication

**Observation.** The firewall allowed the DMZ/HMI side to open Modbus sessions to the
PLC on the OT network. That crossing is exactly what let my interception point at
the PLC (`192.168.95.2`) even though it never appeared in my DMZ scan.

**Why it matters.** This is the path that turns a single compromised DMZ host into a
route to critical control assets. Under the Purdue model and IEC 62443 zone/conduit
guidance, Level 3/DMZ systems should not hold an open conduit straight to Level 1
controllers.

**Recommendation.** Rebuild the industrial DMZ on least-privilege segmentation.
Restrict the conduit by source, destination, port, and protocol so only the specific
HMI and historian hosts can reach the PLC, and only on the ports they need. Where the
data flow is one-directional (for example historian egress), use a data diode or
unidirectional gateway.

**Illustrative timeline:** ~6 weeks.

## Medium-risk findings

### M-1 - ARP spoofing exposure on the local network

**Observation.** A single `arpspoof` against the HMI poisoned its ARP cache and put my
Kali host in the middle of the operator-to-PLC path. Nothing on the segment
challenged the forged replies. This is a Layer 2 issue and applies within the same
subnet or VLAN.

**Why it matters.** ARP poisoning is the enabler for the plaintext capture in H-1 and
for active tampering. It needs no credentials and leaves little trace without
protocol-aware monitoring.

**Recommendation.** Enable Dynamic ARP Inspection with DHCP snooping on managed
switches, add static ARP bindings for fixed critical devices (PLC, HMI, firewall),
and turn on port security to bind switch ports to known MACs. Maps to ATT&CK T0830.

**Illustrative timeline:** ~1 to 2 weeks.

### M-2 - No ICS-aware security monitoring

**Observation.** None of the activity I generated, from the network sweep to the ARP
spoof to the Modbus capture, produced any alert. The attack was silent end to end.

**Why it matters.** In OT, dwell time is the enemy. Without protocol-aware detection,
an attacker can sit on the control path indefinitely and choose the moment to act.

**Recommendation.** Deploy an ICS-aware IDS that parses industrial protocols (Zeek
with its Modbus analyzer, or Suricata/Snort with ICS rule sets), baseline the normal
HMI-to-PLC polling, and forward alerts to a SIEM for correlation and response.

**Illustrative timeline:** ~1 to 2 weeks.

## Low-risk findings

### L-1 - Easy network discovery

**Observation.** A basic nmap sweep of the DMZ enumerated the HMI and the firewall,
with open ports and service banners, in seconds.

**Why it matters.** Cheap reconnaissance speeds up an attacker, especially where
segmentation and monitoring are weak. On its own it is low risk, but it feeds every
later stage.

**Recommendation.** Disable unnecessary services, restrict exposed ports, apply host
firewall rules, and alert on scanning behavior. Maps to ATT&CK T0846.

**Illustrative timeline:** ~2 to 3 weeks.

### L-2 - Missing baseline hardening and patch planning

**Observation.** Several systems still run default settings and have no defined patch
process. ScadaBR, for example, was reachable with the default `admin` account.

**Why it matters.** Default credentials and unpatched, unhardened systems leave
avoidable weaknesses in place over time, and OT patching needs planning so it does
not disrupt the process.

**Recommendation.** Change default passwords, remove unused services, and build an
ICS-safe patch schedule that tests patches in a staging copy before production.
Use vulnerability scanning carefully and only with OT-safe settings.

**Illustrative timeline:** ~2 to 3 weeks.

## Remediation roadmap

I sequenced the work so the cheap, high-value detective controls land first, then
the deeper network changes that carry process risk, then hardening, then a
validation retest.

| Phase | Focus | Priority | Target window |
| --- | --- | --- | --- |
| 1 | ARP protection (DAI, DHCP snooping) and ICS-aware monitoring | Medium | Early April |
| 2 | Protect Modbus (TLS/VPN) and redesign DMZ-to-ICS segmentation | High | April to mid-May |
| 3 | Host hardening, remove unneeded services, patch plan | Low | Mid-May |
| 4 | Authorized validation retest of all new controls | Validation | End of May |

Putting monitoring in Phase 1 is deliberate. It is quick and cheap, and it gives
visibility while the heavier segmentation work in Phase 2 is underway.

## Resource requirements

- Network and ICS engineers for firewall redesign, segmentation, and secure
  communication setup.
- Managed switches that support Dynamic ARP Inspection, DHCP snooping, and port
  security.
- An ICS-aware intrusion detection system and a SIEM for centralized alerting.
- Certificate or PKI support for trusted device authentication.
- An OT-safe vulnerability scanning tool.
- A hardening checklist covering the HMI, historian, operator workstation, and
  related systems.

## Estimated financial impact (illustrative)

Planning figures for a small reference plant, not lab costs. Actual spend depends on
site size, existing gear, and labour rates.

| Risk level | Estimated remediation cost |
| --- | --- |
| High | ~$20,000 |
| Medium | ~$10,000 |
| Low | ~$10,000 |
| **Total** | **~$40,000** |

## Validation plan

After remediation, retest in an authorized lab setting to confirm that:

- Unnecessary access between the DMZ and ICS networks is blocked.
- Only approved systems can reach the PLC, on approved ports only.
- Modbus traffic is encrypted or carried inside an approved tunnel.
- Suspicious Layer 2 activity (ARP spoofing) is detected or prevented.
- IDS and SIEM alerts fire correctly for the tested scenarios.
- Unneeded services are disabled.
- Hardening and patching changes do not disrupt normal plant operation.

## Ethical use

This project is for educational and defensive security learning only. Do not use
this lab, its tools, or these techniques against systems you do not own or lack
written permission to test. The environment stays isolated and is never connected to
public or production networks.
