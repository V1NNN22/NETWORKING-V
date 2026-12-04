---

# MPLS L3VPN Inter-AS Options (A, B, and C) in Networking  
~
## Written By: VINOD N. RATHOD.
~

## What are MPLS L3VPN Inter-AS Options?

- **Definition:** MPLS L3VPN Inter-AS options are three different methods used to connect customer VPN networks across multiple autonomous systems (AS).
- **Purpose:** They allow service providers to deliver VPN connectivity when customer sites are located in different provider networks.
- **Analogy:** Imagine two railway systems operated by different companies. These options define how passengers and luggage move between the two systems.

---

## The 3 Core Inter-AS Options

### 1. Option A: VRF-to-VRF Connection
- **Function:** Each AS connects its customer VRFs directly to the corresponding VRFs in the neighboring AS.
- **Role:** The ASBRs (Autonomous System Boundary Routers) exchange customer routes through ordinary routing protocols.
- **Examples:** ASBR-A has a customer VRF connected to a matching VRF on ASBR-B through a dedicated link.
- **Key Point:** Simple to configure, but requires separate connections and routing arrangements for each VPN.

---

### 2. Option B: VPN-IPv4 Route Exchange
- **Function:** The ASBRs exchange VPN-IPv4 routes using MP-BGP.
- **Role:** They exchange VPN routing information and MPLS labels between autonomous systems.
- **Examples:** ASBR-A advertises a customer's VPN route to ASBR-B along with the required label information.
- **Key Point:** More scalable than Option A, but requires careful MPLS label and route handling between ASBRs.

---

### 3. Option C: Multihop MP-BGP with Labeled Transport
- **Function:** The provider networks exchange VPN routes through multihop MP-BGP sessions between PE routers or route reflectors.
- **Role:** Each AS provides MPLS transport across its own network, allowing traffic to reach the remote VPN destination.
- **Examples:** A PE router in AS 100 exchanges VPN routes with a PE router in AS 200 using MP-BGP, while labeled transport connects the networks.
- **Key Point:** Offers greater scalability and flexibility, but requires more complex routing and label-distribution design.

---

## Key Features

- **Option A:** Uses VRF-to-VRF connections between ASBRs.
- **Option B:** Exchanges VPN routes and labels between ASBRs.
- **Option C:** Uses multihop MP-BGP and labeled transport across AS boundaries.
- **Scalability:** Options B and C generally scale better than Option A for many VPNs.
- **Use Case:** Selected according to network size, operational complexity, and provider requirements.

---

## Why It Matters

- **Inter-Provider Connectivity:** Connects customer VPNs across different service providers.
- **Network Scalability:** Helps providers choose an appropriate architecture as VPN deployments grow.
- **Operational Flexibility:** Supports different levels of routing and MPLS integration.
- **Service Continuity:** Allows customers in separate autonomous systems to communicate through their VPN.

---

## Quick Recap (Mnemonic)

- **A → B → C**
  - **VRF Connection → VPN Route Exchange → Multihop MP-BGP**

---

# THANK YOU!
# ~ **V1NNN22**