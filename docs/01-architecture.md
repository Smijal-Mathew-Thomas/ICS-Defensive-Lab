# 01 - Architecture

## What the lab is

A full virtual chemical plant built on GRFICS, the open-source ICS training
framework from Fortiphyd Logic and Georgia Tech. The reason I picked it is the
physics: the process runs in a Unity 3D simulation, so anything I change in the
control system shows up as real movement in tanks, pressure, and valves rather than
just a number flipping.

## The five machines

| Machine | Role | Notes |
| --- | --- | --- |
| Process simulation | Models the chemical reaction, tank levels, pressure, and flow | Talks to the PLC through simulated remote IO |
| PLC | The controller that reads the process and drives the actuators | Modbus TCP, port 502, at `192.168.95.2` |
| HMI (ScadaBR) | Operator screen for valve positions, flow, pressure, and status | `192.168.90.5` on the DMZ |
| Workstation | Engineering / operator machine | On the OT network |
| pfSense | Firewall between the OT network and the DMZ | Gateway `192.168.90.100` |

The attacker is a Kali VM I placed on the DMZ at `192.168.90.113`.

## The two networks

| Network | Range | Who lives there |
| --- | --- | --- |
| OT / plant floor | `192.168.95.0/24` | PLC, process simulation, workstation |
| DMZ | `192.168.90.0/24` | HMI (ScadaBR), Kali attacker, pfSense interface |

pfSense is the only route between them. The catch is that the operator's HMI sits
on the DMZ but has to poll the PLC on the OT network, so Modbus control traffic
crosses the firewall in both directions.

## How it talks (normal operation)

```
Process sim  <-- remote IO -->  PLC  <== Modbus TCP / 502 ==>  HMI (ScadaBR)
 (physics)                    (control)                        (operator view)
```

The HMI polls the PLC with Modbus read requests and can send writes to change
setpoints. The PLC runs its logic against the simulated process, and the operator
watches it all on the ScadaBR screen. That HMI-to-PLC path across the firewall is
the single most interesting thing to an attacker, which is where the walkthrough
goes next.
