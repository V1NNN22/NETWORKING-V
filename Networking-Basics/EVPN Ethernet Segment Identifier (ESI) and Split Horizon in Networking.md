---

# EVPN Ethernet Segment Identifier (ESI) and Split Horizon in Networking  
~
## Written By: VINOD N. RATHOD.
~

## What are ESI and Split Horizon?

- **Definition:** An Ethernet Segment Identifier (ESI) is a unique identifier used in EVPN to identify an Ethernet segment connected to multiple Provider Edge (PE) routers.
- **Purpose:** ESI and split-horizon mechanisms help EVPN support multihoming while preventing Layer 2 forwarding loops.
- **Analogy:** Imagine two delivery centers connected to the same warehouse. They share a common warehouse identity and use rules to prevent packages from being sent back into the same delivery path repeatedly.

---

## The 4 Core Steps of ESI and Split-Horizon Operation

### 1. Ethernet Segment Identification (Step 1)
- **Function:** A multihomed Ethernet segment is assigned an ESI.
- **Role:** The ESI identifies the same customer-facing segment across multiple PE routers.
- **Examples:** PE1 and PE2 connect to the same customer switch and use the same ESI to identify that connection.

---

### 2. ESI Advertisement (Step 2)
- **Function:** PE routers advertise Ethernet Segment information through EVPN BGP.
- **Role:** They use the EVPN Ethernet A-D per ES route to communicate Ethernet segment membership and related information.
- **Examples:** PE1 and PE2 advertise the same ESI so other PEs can identify the multihomed segment.

---

### 3. Split-Horizon Label Assignment (Step 3)
- **Function:** In all-active multihoming, each PE advertises an ESI label for the Ethernet segment.
- **Role:** The label helps receiving PEs identify traffic that originated from that Ethernet segment.
- **Examples:** PE1 advertises an ESI label associated with the shared customer segment.

---

### 4. Split-Horizon Filtering (Step 4)
- **Function:** A PE checks the ESI label when receiving traffic from the EVPN network.
- **Role:** It prevents traffic received from an Ethernet segment from being forwarded back onto that same segment through another PE.
- **Examples:** If traffic originated from a multihomed segment through PE1, PE2 uses the ESI label to avoid sending that traffic back to the same segment.

---

## Key Features

- **Unique Segment Identity:** ESI identifies a multihomed Ethernet segment.
- **EVPN BGP Signaling:** Ethernet segment information is distributed using EVPN routes.
- **Loop Prevention:** Split horizon prevents traffic from returning to its originating Ethernet segment.
- **All-Active Multihoming:** Multiple PE routers can forward traffic while applying split-horizon protection.
- **Mass Withdrawal:** Ethernet A-D per ES routes help rapidly withdraw reachability when a PE or Ethernet segment fails.

---

## Why It Matters

- **Layer 2 Loop Prevention:** Reduces the risk of forwarding loops in multihomed EVPN networks.
- **High Availability:** Supports customer connectivity through multiple PE routers.
- **Traffic Efficiency:** Prevents unnecessary forwarding back toward the originating segment.
- **Scalable Multihoming:** Enables service providers to connect customer networks to multiple provider-edge devices.

---

## Quick Recap (Mnemonic)

- **I → A → L → F**
  - **Identify → Advertise → Label → Filter**

---

# THANK YOU!
# ~ **V1NNN22**