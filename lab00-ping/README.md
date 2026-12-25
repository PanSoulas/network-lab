# Lab 00 – Basic Connectivity & Subnet Masks

A first lab in Cisco Packet Tracer to explore how IP addresses and subnet masks decide whether two hosts can communicate.

## Topology

- 2 PCs (PC0, PC1)
- 1 switch (Cisco 2960)
- Each PC connected to the switch with a copper straight-through cable

## Initial Addressing

| Device | IP address   | Subnet mask   |
|--------|--------------|---------------|
| PC0    | 192.168.1.10 | 255.255.255.0 |
| PC1    | 192.168.1.11 | 255.255.255.0 |

## Tests

### Test 1 – Same subnet
**Change:** None (initial setup).
**Result:** `ping 192.168.1.11` from PC0 → 4/4 replies, 0% loss.
**Why:** With mask `255.255.255.0`, the network part is the first three octets. Both PCs are in network `192.168.1.0`, so PC0 sends the packet directly through the switch.

### Test 2 – Different third octet
**Change:** PC1 IP changed to `192.168.2.11` (mask unchanged).
**Result:** 100% packet loss.
**Why:** PC0 is now in `192.168.1.0` and PC1 in `192.168.2.0`. PC0 sees the destination as a different network and tries to forward it to a default gateway (router). There is none, so the packet never leaves.
The PCs are still **physically** connected to the same switch, but **logically** they are in different networks.

### Test 3 – Mask changed on one PC only
**Change:** PC1 mask changed to `255.255.0.0`. PC0 left at `255.255.255.0` (my mistake).
**Result:** `Request timed out` – 100% packet loss.
**Why:** Each device decides with **its own** mask. PC0 still uses `/24`, so it still considers `192.168.2.11` a remote network and drops the packet, no matter what PC1's settings are.
**How I found it:** Checked both PCs with `ipconfig` and noticed the masks didn't match.

### Test 4 – Mask changed on both PCs
**Change:** Mask `255.255.0.0` on both PCs.
**Result:** 4/4 replies, 0% loss.
**Why:** Now the network part is only the first two octets (`192.168`), so both PCs are in the same network `192.168.0.0`. The third octet is part of the host portion.

## Other Observations

- When a cable is connected, the link lights are orange for a few seconds before turning green. This is the switch running **STP** (Spanning Tree Protocol) to check that the new link doesn't create a loop before forwarding traffic.
- `TTL=128` appears in the replies – to be explored in a later lab with routers.

## Key Takeaways

- The subnet mask splits an IP address into a **network** part and a **host** part.
- Two hosts communicate directly only if they are in the same network **according to each one's own mask**.
- Physical connectivity (cables, switch) is not enough – the logical (IP) configuration must also match.
- Usable hosts per subnet = 2ⁿ − 2 (n = host bits):
  - `/24` (255.255.255.0) → 2⁸ − 2 = **254**
  - `/16` (255.255.0.0) → 2¹⁶ − 2 = **65,534**
- Troubleshooting rule: **verify the actual configuration first** (`ipconfig`) before assuming anything.

## Files

- `lab00.pkt` – Packet Tracer file 
