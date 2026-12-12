---

# RSVP-TE Fast Reroute (FRR) in Networking  
~
## Written By: VINOD N. RATHOD.
~

## What is RSVP-TE Fast Reroute?

- **Definition:** RSVP-TE Fast Reroute (FRR) is a protection mechanism used in MPLS networks to redirect traffic around a failed link or router using pre-established backup paths.
- **Purpose:** It minimizes packet loss and service interruption while the network's normal routing and traffic-engineering mechanisms converge.
- **Analogy:** Imagine a train travelling on a railway track. If one section suddenly becomes unavailable, a pre-planned alternate track allows the train to continue without waiting for a completely new route.

---

## The 4 Core Steps of RSVP-TE FRR Operation

### 1. Primary LSP Establishment (Step 1)
- **Function:** The network establishes a primary Label Switched Path (LSP) using RSVP-TE.
- **Role:** The path carries traffic through the selected MPLS network route.
- **Examples:** Router R1 establishes an LSP through R2 and R3 to reach R4.

---

### 2. Backup Path Calculation (Step 2)
- **Function:** The network calculates an alternate protection path before a failure occurs.
- **Role:** It identifies a backup route that avoids the protected link or node.
- **Examples:** If the R2-R3 link is protected, the backup path may use R2-R5-R3 instead.

---

### 3. Failure Detection and Traffic Switching (Step 3)
- **Function:** A Point of Local Repair (PLR) detects a failure affecting the protected path.
- **Role:** The PLR immediately redirects traffic onto the pre-established backup path.
- **Examples:** If the R2-R3 link fails, R2 redirects traffic through R5 instead of waiting for full network convergence.

---

### 4. Network Recovery and Path Restoration (Step 4)
- **Function:** The network's control plane responds to the failure and calculates or signals an updated path.
- **Role:** Traffic can eventually move to a restored or newly optimized LSP.
- **Examples:** After the failed link is repaired, the network can return traffic to the preferred primary path according to its configuration.

---

## Key Features

- **Pre-established Backup:** Protection paths are prepared before failures occur.
- **Local Repair:** The PLR redirects traffic without waiting for end-to-end route recalculation.
- **Link Protection:** Protects traffic against a failure of a specific link.
- **Node Protection:** Can protect against failure of an adjacent downstream router when a suitable backup path exists.
- **Reduced Packet Loss:** Helps maintain traffic forwarding during network failures.

---

## Why It Matters

- **High Availability:** Keeps MPLS services running during network failures.
- **Fast Recovery:** Reduces the time required to restore traffic forwarding.
- **Service Protection:** Helps protect real-time applications and business-critical traffic.
- **Network Resilience:** Provides an additional protection layer for service-provider networks.

---

## Quick Recap (Mnemonic)

- **P → C → S → R**
  - **Primary LSP → Calculate Backup → Switch Traffic → Restore**

---

# THANK YOU!
# ~ **V1NNN22**