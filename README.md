# Breaking Into a Virtual Chemical Plant (ICS/SCADA Lab)

I wanted to understand why people say industrial control systems are "insecure by
design," so instead of reading about it I built a working chemical plant in a
virtual lab and attacked it myself. This repo is the write-up: how the plant is
wired, how I got in the middle of its control traffic, what I saw in the packets,
and what would have stopped me.

**Author:** Smijal Mathew Thomas · [GitHub](https://github.com/Smijal-Mathew-Thomas)
**Lab base:** [GRFICS](https://github.com/Fortiphyd/GRFICSv2) (Graphical Realism Framework for Industrial Control Simulation) by Fortiphyd Logic and Georgia Tech
**Skills:** OT/ICS networking · Modbus TCP · adversary-in-the-middle · Wireshark · MITRE ATT&CK for ICS

> Everything below ran in an isolated VirtualBox lab. See the [safety note](#a-note-on-safety) before the license.

---

## The plant

The lab simulates a chemical plant with feed tanks, a reactor, and product and purge streams. Sensors track the tank levels, pressure, and flow, while valves control how material moves through the process. On the left is the 3D view of the physical plant. On the right is the same plant as the operator sees it in the ScadaBR HMI. When I captured these, both were reading a tank level of about 44% and a pressure near 2690 kPa.

![The GRFICS chemical process in the Unity simulation](images/plant-simulation.png)

![The same plant in the ScadaBR operator HMI](images/scadabr-hmi.png)

Under the hood there are five machines doing one job each:

| Machine | Job |
| --- | --- |
| Process simulation | The physics: chemical reaction, tank levels, pressure, flow |
| PLC | The controller. Reads the process and drives the valves, speaks Modbus TCP |
| HMI (ScadaBR) | The operator screen: valve positions, flow rates, pressure, status |
| Workstation | Engineering / operator box |
| pfSense | Firewall that splits the network in two |

## How the network is laid out

The lab is split into two networks with the pfSense firewall between them. The plant
floor (the PLC, the simulation, the workstation) sits on the OT network,
`192.168.95.0/24`. The HMI sits out on the DMZ, `192.168.90.0/24`, along with my
Kali box. The important detail is that the operator's HMI has to reach across the
firewall to talk to the PLC, so control traffic crosses the boundary.

![Subnets and roles: OT 192.168.95.0/24 and DMZ 192.168.90.0/24 split by pfSense](images/network-topology.jpg)

![VM layout: HMI and Kali on 192.168.90, Sim, PLC and Workstation on 192.168.95, pfSense in the middle](images/network-layout.jpg)

Normal traffic looks like this. The HMI asks the PLC for data, the request goes
through pfSense on port 502, the PLC answers, and the HMI redraws the screen.

![Traffic flow: HMI to pfSense to PLC on port 502 and back](images/traffic-flow.jpg)

## The attack, step by step

I put myself in the shoes of an attacker who already landed on the DMZ (my Kali
box) and wanted to reach the plant floor without touching the PLC directly.

### 1. Look around

First I mapped the DMZ with nmap to see what was reachable.

```bash
ip a                          # I'm 192.168.90.113 on eth1
sudo nmap 192.168.90.0/24
```

That turned up the ScadaBR HMI at `192.168.90.5` and the pfSense firewall at
`192.168.90.100`. The PLC was nowhere in the results, because it lives on the
other network behind the firewall. To find it I had to watch the HMI talk to it.

![nmap sweep of the DMZ finding the HMI and pfSense, then the arpspoof command](images/recon-nmap.jpg)

### 2. Get in the middle

One command was enough to slide between the HMI and its path to the PLC. `arpspoof`
lies to the HMI about who owns the gateway MAC, so the HMI starts sending its
traffic through my machine instead.

```bash
sudo arpspoof 192.168.90.5
```

From here I was relaying the HMI's traffic and quietly copying it. In MITRE terms
this is an adversary-in-the-middle ([T0830](https://attack.mitre.org/techniques/T0830/)).

### 3. Read the control traffic

I opened Wireshark on the spoofed interface and filtered for Modbus.

```
Filter:  tcp.port == 502 or modbus
```

The traffic was completely in the clear. I could read the whole operator-to-PLC
conversation, and it handed me the two things I wanted:

- The PLC's real address on the protected network: `192.168.95.2`.
- The live process state. A Read Coils request (function code 1) came back with
  bit 40 set to 0, which in this plant means it is running. Read Input Registers
  (function code 4) exposed the process values.

![Wireshark showing plaintext Modbus between HMI 192.168.90.5 and PLC 192.168.95.2, Read Coils bit 40 = 0](images/wireshark-modbus.jpg)

No exploit, no password, no crash. A foothold on the DMZ plus one ARP spoof gave me
full visibility into how the plant was running.

## What I found

The short version: **Modbus trusts anyone who can reach it.** Here is what that
meant in practice, and why each one matters beyond the lab. More detail and the
ATT&CK mapping is in [`docs/03-findings.md`](docs/03-findings.md).

**1. The control traffic is readable by anyone on the wire.** Modbus TCP has no
encryption, so every function code and register value travels as plain text. I did
not decrypt anything. I just read it. That is enough to learn exactly how the plant
is running and to plan a precise attack. This is a known property of the protocol,
not a lab bug ([Modbus security overview](https://www.trout.software/blog/how-to-secure-modbus-tcp-best-practices-for-modern-ics-networks)).

**2. I could insert myself into operator-to-PLC traffic with one command.** The
DMZ did nothing to stop ARP poisoning, so a single `arpspoof` put me in the middle
of live control traffic. Once you are in the middle you can read everything, and
with a protocol that has no integrity checks you can also change it in transit.

**3. Segmentation helped, but the crossing traffic leaked the plant floor.** The
PLC never showed up in my DMZ scan, which is the firewall doing its job. But
because the HMI's Modbus traffic crossed the boundary in the clear, it pointed me
straight at the PLC at `192.168.95.2`. Segmentation slows an attacker down; it does
not help once the sensitive traffic itself is exposed.

**4. Reading was trivial, and writing would have been just as trivial.** Modbus has
no authentication, so the same position that let me read coils would let me send
write commands to change them, for example writing a coil to stop the process or
move a valve. Any host that can open a session to port 502 can issue those commands
with no credential ([Modbus has no authentication](https://www.trout.software/blog/securing-modbus-tcp-networks-beyond-basic-firewall-rules)).
I did not run destructive writes, but nothing was standing in the way. In MITRE
terms that is an Unauthorized Command Message ([T0855](https://attack.mitre.org/versions/v18/techniques/T0855/)).

I wrote these up as a formal report with severity ratings, a remediation roadmap,
cost estimates, and a validation plan in
[`docs/05-security-assessment.md`](docs/05-security-assessment.md).

## How I would defend it

Each step of my attack has a control that breaks it. Full version in
[`docs/04-defenses.md`](docs/04-defenses.md).

- **Keep the plant floor unreachable.** Firewall rules should allow Modbus (port
  502) only from the specific HMI and historian hosts that need it, and block
  everything else from the OT network. This is the layered, defense-in-depth
  approach CISA recommends for ICS.
- **Kill ARP spoofing at the switch.** Static ARP entries plus Dynamic ARP
  Inspection drop the forged replies my attack depended on.
- **Stop sending control traffic in the clear.** Where the gear supports it, use
  Modbus over TLS; where it does not, tunnel the OT traffic through a VPN so a
  capture is useless. MITRE calls this Communication Authenticity
  ([M0802](https://attack.mitre.org/mitigations/M0802/)).
- **Watch the protocol.** Zeek with its Modbus analyzer and Suricata with ICS rules
  will flag a new host in the conversation and any unexpected write command, then
  feed those alerts to a SIEM.

## What I took away from it

The part that stuck with me is how little I needed. I did not exploit a single
vulnerability. I used the protocol exactly as designed, and the design assumes a
trusted network. That is the whole lesson of OT security in one afternoon: the
protections have to live in the network and the monitoring, because the protocol
will not save you.

## Repo contents

```
ICS-Defensive-Lab/
├── README.md
├── images/            # the real lab screenshots and diagrams
├── docs/
│   ├── 01-architecture.md      # machines, networks, data flow
│   ├── 02-attack-walkthrough.md# every command, with output
│   ├── 03-findings.md          # findings + MITRE ATT&CK for ICS
│   ├── 04-defenses.md          # a fix for each finding
│   ├── 05-security-assessment.md # formal report: severity, roadmap, cost, validation
│   └── references.md           # sources I used
├── LICENSE
└── .gitignore
```

## A note on safety

This is a training lab on an isolated network. Running Modbus writes against real
equipment can damage a plant and hurt people. These notes are for defenders and
must never be pointed at sy
