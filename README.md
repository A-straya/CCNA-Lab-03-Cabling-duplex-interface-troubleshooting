[![CCNA Lab 03 — Cabling, Duplex & Interface Troubleshooting](assets/banner.svg)](assets/banner.svg)

![fault](https://img.shields.io/badge/FAULT-DUPLEX%20MISMATCH-ff3b3b?style=for-the-badge&labelColor=010b0e)
![status](https://img.shields.io/badge/STATUS-RESOLVED-00ffb0?style=for-the-badge&labelColor=010b0e)
![platform](https://img.shields.io/badge/PLATFORM-Cisco%20Packet%20Tracer-0078d4?style=for-the-badge&labelColor=010b0e)
![operator](https://img.shields.io/badge/AUTHOR-A--straya-00ffb0?style=for-the-badge&labelColor=010b0e)

### Lab 03 — Cabling, Duplex & Interface Troubleshooting

*Atlas Media Co just had a junior tech finish a quick office rewire. Everything "looks" connected, but one PC keeps dropping packets and file transfers randomly stall. Nothing was changed on purpose — it's your job to find what's actually wrong using nothing but cable logic and `show interfaces`.*

---

## `0x00` — Scenario

**Atlas Media Co** had a small office network re-cabled over the weekend. Monday morning, most things work fine — except **PC1**, which has intermittent connectivity: pings to it succeed sometimes and time out other times, and large file transfers are painfully slow even though the link light is green.

Nothing was "unplugged." The problem is more subtle than that — this lab is built around the two most common Layer 1/2 problems in a real office network: **using the wrong cable type**, and a **duplex mismatch** that doesn't fully break a link but silently kills its performance.

---

## `0x01` — Objectives

- [ ] Identify the correct cable type required for every link in the topology
- [ ] Use `show interfaces` to read error counters and spot what a healthy vs. unhealthy link looks like
- [ ] Locate the specific interface with a duplex mismatch
- [ ] Correct the duplex setting and confirm the fault clears
- [ ] Understand when a rollover (console) cable is used vs. straight-through vs. crossover

---

## `0x02` — Devices

| Device | Quantity |
|---|---|
| Cisco 2960 Switches | 2 (SW1, SW2) |
| Cisco Router (console demo only) | 1 (R1) |
| PCs | 4 (PC1–PC4) |
| Admin laptop (console connection) | 1 |

---

## `0x03` — Topology

[![Atlas Media Co troubleshooting topology](assets/topology.svg)](assets/topology.svg)

🟢 healthy link &nbsp;·&nbsp; 🔴 duplex mismatch (CRC/late collisions climbing) &nbsp;·&nbsp; 🟠 rollover console link

---

## `0x04` — Cable Type Reference

| Connection | Correct cable | Why |
|---|---|---|
| PC → Switch | Straight-through (copper) | Different device types (host ↔ switch) |
| Switch → Switch | Crossover *(or straight-through if both switches support Auto-MDIX)* | Same device type — without Auto-MDIX, pins need to cross |
| Router → Switch | Straight-through (copper) | Different device types |
| PC → Router console port | Rollover (console cable) | Not a data link at all — used purely for terminal/CLI access |
| Router → Router (serial WAN) | Serial DCE/DTE | Not Ethernet — a completely different physical layer |

> Modern Cisco switches/routers support **Auto-MDIX**, which automatically detects and corrects for the wrong cable type on Gigabit interfaces. Packet Tracer still models older FastEthernet behavior realistically enough that getting this wrong on a switch-to-switch link can cause a real problem — which is exactly what this lab tests.

---

## `0x05` — The Introduced Fault

On **SW1, interface FastEthernet0/1** (connected to PC1), the port was manually hard-set to:
```
SW1(config-if)# speed 100
SW1(config-if)# duplex full
```
...while PC1's NIC is left on **auto-negotiate**. When one side hard-codes its settings and the other side auto-negotiates, auto-negotiation fails silently and defaults to **half-duplex**, while the hard-coded side stays **full-duplex**. The result is a classic **duplex mismatch**: the link stays up, pings mostly work, but under any real traffic load you get late collisions, CRC errors, and awful throughput.

---

## `0x06` — Troubleshooting Steps

### Step 1 — Confirm the symptom
```
PC1> ping SW1
```
Notice intermittent replies rather than a hard failure — that's the signature of a duplex mismatch, not a cabling or addressing problem.

### Step 2 — Check the suspect interface
```
SW1# show interfaces FastEthernet0/1
```
Look for:
- `Half-duplex` or `Full-duplex` status that doesn't match what you'd expect
- A climbing `CRC` error count
- A climbing `late collision` count — **late collisions are the single clearest sign of a duplex mismatch** in real Cisco environments

### Step 3 — Compare against a healthy port
```
SW1# show interfaces FastEthernet0/2
```
`Fa0/2` (PC2's port) should show clean counters and matching duplex on both ends — use this as your "known good" baseline for comparison.

### Step 4 — Fix the mismatch
The simplest, most reliable fix is to let both sides auto-negotiate instead of hard-coding one side:
```
SW1(config)# interface FastEthernet0/1
SW1(config-if)# speed auto
SW1(config-if)# duplex auto
```

### Step 5 — Clear counters and re-verify
Error counters don't reset on their own — clear them so you can confirm the fix actually worked, not just that old errors are still sitting there:
```
SW1# clear counters FastEthernet0/1
SW1# show interfaces FastEthernet0/1
```
Errors should stay at zero as new traffic crosses the link.

### Step 6 — Re-test from PC1
```
PC1> ping SW1
```
Replies should now be consistent, with no drops.

---

## `0x07` — Verification Commands

```
show interfaces
show interfaces status
show interfaces FastEthernet0/1
show cdp neighbors
clear counters
ping
```

- [ ] `Fa0/1` shows matching duplex on both the switch and PC1's NIC
- [ ] CRC and late-collision counters stay at zero after clearing and retesting
- [ ] PC1 ping success rate is consistently 100%, not intermittent

---

## `0x08` — Key Concepts Practiced

| Concept | Where it's used |
|---|---|
| Cable type selection | Identifying straight-through vs. crossover vs. rollover per link |
| Duplex negotiation | Diagnosing a mismatch between hard-set and auto-negotiated ports |
| Interface error counters | Reading `show interfaces` output to find CRC/late-collision signatures |
| Baseline comparison | Using a healthy port (Fa0/2) to recognize what "normal" looks like |
| Auto-MDIX | Understanding why modern switch-to-switch links tolerate the "wrong" cable |

---

## `0x09` — Repository Structure

```
CCNA-Lab-03-Cabling-Duplex/
├── README.md
├── CCNA-Lab-03-Cabling-Duplex.pkt
└── assets/
    ├── banner.svg
    └── topology.svg
```

---

🔌 Cisco Packet Tracer lab · Layer 1/2 troubleshooting · for learning purposes only
Maintained by **A-straya**
