---

# BGP PIC Core (Prefix Independent Convergence) in Networking  
~
## Written By: VINOD N. RATHOD.  
~

## What is BGP PIC Core?  
- **Definition:** BGP Prefix Independent Convergence (PIC) Core is a fast-failover mechanism that allows a router in a service-provider core to switch traffic to a precomputed backup next hop when a primary core path fails.
- **Purpose:** It reduces traffic disruption by avoiding the need to recalculate forwarding information separately for every affected BGP prefix.
- **Analogy:** Imagine a delivery network where thousands of packages use the same highway. If that highway closes, the system redirects traffic to a preplanned alternative road instead of calculating a new route for every package.

---  

## The 4 Core Steps of BGP PIC Core Operation  

### 1. Learn Multiple Core Paths  
- **Function:** The router learns multiple eligible paths toward a destination through the service-provider core.
- **Role:** Provides primary and backup next-hop options.
- **Examples:** A provider router has two possible core paths toward a remote PE router.

---  

### 2. Prepare Backup Forwarding Information  
- **Function:** The router maintains backup next-hop information in its forwarding structures.
- **Role:** Prepares the forwarding plane for rapid recovery without waiting for full per-prefix route recalculation.
- **Examples:** Thousands of VPN prefixes share a common primary core next hop and have an eligible backup next hop prepared.

---  

### 3. Detect Core Path Failure  
- **Function:** The router detects that the primary core next hop or link is unavailable.
- **Role:** Triggers the fast-failover process.
- **Examples:** A core link between two provider routers fails, making the primary next hop unusable.

---  

### 4. Switch Traffic to the Backup Path  
- **Function:** The forwarding plane redirects affected traffic through the precomputed backup next hop.
- **Role:** Restores forwarding for many affected prefixes without independently recalculating every prefix.
- **Examples:** Thousands of VPN routes switch to an alternative core path after the primary next hop fails.

---  

## Key Features  
- **Fast Convergence:** Reduces forwarding recovery time after eligible core failures.
- **Precomputed Backup Paths:** Maintains alternative forwarding information before failures occur.
- **Prefix Independence:** Allows many prefixes to benefit from a shared next-hop recovery mechanism.
- **Core Network Protection:** Focuses on failures within the provider core.
- **High Availability:** Commonly used in large MPLS and service-provider networks.

---  

## Why It Matters  
- **Reduces Packet Loss:** Helps minimize traffic disruption during core failures.
- **Protects Large Routing Tables:** Avoids waiting for every affected prefix to be recalculated independently.
- **Improves VPN Availability:** Helps maintain forwarding for large numbers of customer VPN routes.
- **Faster Recovery:** Supports rapid traffic restoration when backup paths are available.

**Important:** PIC Core and PIC Edge protect different parts of the network. PIC Core focuses on failures inside the provider core, while PIC Edge focuses on failures involving edge next hops. Actual recovery depends on failure detection, preinstalled backup paths, and platform support.

---  

## Quick Recap (Mnemonic)  
- **Learn → Prepare → Detect → Switch**  
  - **Learn core paths → Install backup forwarding → Detect core failure → Redirect affected traffic**  

---  


# THANK YOU!  
# ~ **V1NNN22**