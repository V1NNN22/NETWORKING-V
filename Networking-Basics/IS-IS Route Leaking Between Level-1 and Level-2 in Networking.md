---

# IS-IS Route Leaking Between Level-1 and Level-2 in Networking  
~
## Written By: VINOD N. RATHOD.
~

## What is IS-IS Route Leaking?

- **Definition:** IS-IS Route Leaking is a mechanism that allows selected routing information to be shared between Level-1 (L1) and Level-2 (L2) areas.
- **Purpose:** It provides controlled connectivity between different IS-IS areas and allows routers to learn specific inter-area routes instead of relying only on a default route.
- **Analogy:** Imagine different city departments maintaining separate maps. Route leaking allows selected road information from one department to be shared with another when necessary.

---

## The 4 Core Steps of IS-IS Route Leaking Operation

### 1. Level-1 and Level-2 Area Separation (Step 1)
- **Function:** IS-IS divides the routing domain into Level-1 and Level-2 areas.
- **Role:** L1 routers maintain routing information within their own area, while L2 routers provide connectivity between areas.
- **Examples:** Router A belongs to Area 49.0001, while Router B belongs to Area 49.0002.

---

### 2. Route Selection (Step 2)
- **Function:** An L1/L2 router identifies routes that should be shared between routing levels.
- **Role:** Route leaking policies determine which prefixes are advertised across the level boundary.
- **Examples:** An L1/L2 router selects a specific external prefix to advertise into its L1 area.

---

### 3. Route Advertisement (Step 3)
- **Function:** The router advertises selected routes into the other IS-IS level.
- **Role:** IS-IS uses LSP information and route-leaking mechanisms to distribute the selected prefixes.
- **Examples:** A route learned at Level-2 is advertised into Level-1 with appropriate reachability information.

---

### 4. Route Calculation and Forwarding (Step 4)
- **Function:** Routers update their link-state databases and calculate routes using the leaked information.
- **Role:** They can select a specific inter-area route instead of relying solely on the nearest L1/L2 router's default route.
- **Examples:** An L1 router learns a specific prefix from another area and forwards traffic toward the appropriate exit router.

---

## Key Features

- **Inter-Level Route Sharing:** Allows selected prefixes to cross L1/L2 boundaries.
- **Controlled Advertisement:** Route policies determine which routes are leaked.
- **Improved Reachability:** Provides more specific routing information to routers.
- **Flexible Network Design:** Supports complex multi-area IS-IS deployments.
- **Policy-Based Control:** Helps manage route visibility and traffic paths.

---

## Why It Matters

- **Better Path Selection:** Routers can use specific routes instead of relying only on a default route.
- **Network Scalability:** Maintains hierarchical routing while allowing controlled information sharing.
- **Traffic Engineering:** Helps influence how traffic moves between IS-IS areas.
- **Operational Flexibility:** Gives network engineers greater control over inter-area reachability.

---

## Quick Recap (Mnemonic)

- **S → S → A → C**
  - **Separate → Select → Advertise → Calculate**

---

# THANK YOU!
# ~ **V1NNN22**