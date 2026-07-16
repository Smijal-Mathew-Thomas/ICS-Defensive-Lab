# 03 - Findings

I rated these for a lab on a simple High / Medium scale and mapped each to MITRE
ATT&CK for ICS.

## F-01 - Control traffic is readable by anyone on the network (High)

**What I saw.** With Wireshark on the spoofed link I read the full HMI-to-PLC
conversation in clear text, including the function codes and register values, and I
could tell from Read Coils bit 40 = 0 that the plant was running.

**Why it matters.** Modbus TCP has no encryption, so confidentiality of the whole
process depends only on nobody being able to see the packets. Once that assumption
breaks, an attacker learns exactly how the plant runs and can plan a precise, quiet
attack. This is how the protocol works, not a lab misconfiguration.

**ATT&CK for ICS:** T0842 Network Sniffing, T0801 Monitor Process State.

## F-02 - The network allows adversary-in-the-middle with one command (High)

**What I saw.** A single `arpspoof 192.168.90.5` put my Kali box between the HMI and
its path to the PLC. Nothing on the DMZ questioned the forged ARP replies.

**Why it matters.** From the middle I could read all control traffic, and because
Modbus has no message integrity, a determined attacker could also alter requests
and responses as they pass through.

**ATT&CK for ICS:** T0830 Adversary-in-the-Middle.

## F-03 - Cross-boundary traffic exposed the protected PLC (Medium)

**What I saw.** The PLC never appeared in my DMZ scan, but its address,
`192.168.95.2` on the OT network, was visible inside the intercepted HMI traffic.

**Why it matters.** The firewall did its job of hiding the plant floor, but the
value of that segmentation drops to near zero when the sensitive traffic crosses the
boundary in the clear and names the target for you.

**ATT&CK for ICS:** T0846 Remote System Discovery.

## F-04 - Unauthenticated writes would allow command injection (High, not exercised)

**What I saw.** I only read data, but Modbus write function codes (5, 6, 15, 16)
carry the same lack of authentication as the reads I captured.

**Why it matters.** From the same on-path position I could send a write coil or
write register command to change the process, for example to stop the plant or move
a valve, with no credential required. In a real plant that is the difference between
spying and sabotage.

**ATT&CK for ICS:** T0855 Unauthorized Command Message, T0831 Manipulation of Control.

## The chain at a glance

| Stage | What I did | ATT&CK for ICS |
| --- | --- | --- |
| Recon | nmap sweep of the DMZ | T0842 / T0846 |
| Position | ARP spoof the HMI | T0830 |
| Collect | Read plaintext Modbus | T0842 / T0801 |
| (Possible) Impact | Unauthenticated Modbus writes | T0855 / T0831 |
