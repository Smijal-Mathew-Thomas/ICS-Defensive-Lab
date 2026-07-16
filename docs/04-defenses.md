# 04 - Defenses

Each control here breaks a specific step of my attack. Together they are the
layered, defense-in-depth model that CISA recommends for ICS networks.

## Lock down the plant floor (breaks F-03, limits F-04)

Firewall rules on pfSense should permit Modbus (port 502) only from the specific HMI
and historian hosts that genuinely need it, and deny everything else any route into
the OT network. Follow the Purdue model so a foothold on the DMZ does not translate
into reach onto the plant floor.

## Stop ARP spoofing at Layer 2 (breaks F-02)

- Set static ARP entries for the HMI, firewall, and other fixed hosts.
- Turn on Dynamic ARP Inspection with DHCP snooping on managed switches so forged
  ARP replies get dropped.
- Use switch port security to bind ports to known MAC addresses.

## Take the traffic out of the clear (breaks F-01)

- Where the equipment supports it, move to Modbus over TLS so the traffic is
  authenticated and encrypted.
- Where it does not, tunnel OT traffic through IPsec or a site VPN so a capture is
  useless. MITRE calls this Communication Authenticity (M0802).

## Watch what you cannot prevent (catches F-02 and F-04)

- Run Zeek with its Modbus analyzer to log every function code and flag unexpected
  writes.
- Add Suricata or Snort with ICS rule sets to alert on ARP anomalies and out-of-
  profile command messages.
- Baseline the normal HMI-to-PLC polling so a new talker on the wire stands out, and
  forward the alerts to a SIEM.

## Mapping fixes to findings

| Finding | Main control |
| --- | --- |
| F-01 Plaintext Modbus | Modbus over TLS or a VPN tunnel |
| F-02 ARP spoofing | Static ARP + Dynamic ARP Inspection |
| F-03 PLC exposed via crossing traffic | Purdue segmentation + firewall allowlist |
| F-04 Unauthenticated writes | Zeek / Suricata detection + strict firewall rules |
