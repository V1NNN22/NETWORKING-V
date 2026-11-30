---

# BGP Multipath Load Sharing in Networking  
~
## Written By: VINOD N. RATHOD.  
~

## What is BGP Multipath Load Sharing?  
- **Definition:** BGP Multipath Load Sharing is a mechanism that allows a router to install multiple eligible BGP paths for the same destination into its forwarding table.
- **Purpose:** It distributes network traffic across multiple paths instead of sending all traffic through a single best path.
- **Analogy:** Imagine a toll plaza with four open lanes. Instead of directing every vehicle into one lane, traffic is distributed across all available lanes.

---  

## The 4 Core Steps of BGP Multipath Load Sharing  

### 1. Learn Multiple BGP Paths  
- **Function:** A router receives multiple advertisements for the same destination prefix from different BGP neighbors.
- **Role:** Provides alternative paths that may be eligible for multipath installation.
- **Examples:** A router learns three paths to `203.0.113.0/24` through three different next hops.

---  

### 2. Compare Path Attributes  
- **Function:** BGP evaluates path attributes such as LOCAL_PREF, AS_PATH, ORIGIN, MED, and next-hop information.
- **Role:** Determines whether multiple paths satisfy the platform's multipath eligibility conditions.
- **Examples:** Two paths have equal LOCAL_PREF, AS_PATH length, ORIGIN, and MED, making them candidates for multipath selection under the configured rules.

---  

### 3. Install Multiple Paths  
- **Function:** The router installs multiple eligible paths into the routing and forwarding tables.
- **Role:** Creates multiple forwarding options for the same destination.
- **Examples:** Three eligible next hops are installed for `203.0.113.0/24`.

---  

### 4. Distribute Traffic Across Paths  
- **Function:** The forwarding plane distributes traffic across the installed next hops using a load-sharing algorithm.
- **Role:** Uses available network paths to distribute traffic and improve link utilization.
- **Examples:** Different traffic flows are assigned to different next hops using hash-based load balancing.

---  

## Key Features  
- **Multiple Next Hops:** Supports multiple forwarding paths for one destination.
- **Load Distribution:** Spreads traffic across eligible paths.
- **ECMP Integration:** Commonly uses Equal-Cost Multipath forwarding.
- **Hash-Based Forwarding:** Often distributes flows using packet-header information.
- **Configurable Path Selection:** Maximum paths and eligibility rules depend on router configuration and vendor implementation.

---  

## Why It Matters  
- **Better Bandwidth Utilization:** Uses multiple available network links.
- **Improved Resilience:** Provides alternative paths if one next hop becomes unavailable.
- **Traffic Distribution:** Helps prevent one link from carrying all traffic.
- **Network Scalability:** Supports large networks with multiple upstream connections.

**Important:** BGP multipath does not automatically guarantee equal traffic distribution. Hashing, flow sizes, path capacity, and multipath configuration influence the actual traffic split.

---  

## Quick Recap (Mnemonic)  
- **Learn → Compare → Install → Distribute**  
  - **Receive multiple routes → Check eligibility → Install multiple next hops → Share traffic across paths**  

---  


# THANK YOU!  
# ~ **V1NNN22**