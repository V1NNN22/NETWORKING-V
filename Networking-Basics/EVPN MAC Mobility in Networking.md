---

# EVPN MAC Mobility in Networking  
~
## Written By: VINOD N. RATHOD.  
~

## What is EVPN MAC Mobility?  
- **Definition:** EVPN MAC Mobility is a mechanism that allows a network to detect when a MAC address moves from one Ethernet segment or location to another and update its forwarding information.
- **Purpose:** Prevents traffic from being forwarded to an outdated location when a virtual machine, server, or endpoint moves between different network attachment points.
- **Analogy:** Imagine a person moving from one office to another. The office directory must update their location so visitors are not sent to the old office.

---  

## The 4 Core Steps of EVPN MAC Mobility Operation  

### 1. MAC Address Learning (Step 1)  
- **Function:** A Virtual Ethernet Segment (VTEP) or PE router learns a host's MAC address on a local Ethernet segment.
- **Role:** Establishes the initial association between the MAC address and its network location.
- **Examples:** A host with MAC address `00:11:22:33:44:55` is initially learned by VTEP-1.

---  

### 2. MAC Address Movement (Step 2)  
- **Function:** The host moves to another attachment point, such as a different VTEP or Ethernet segment.
- **Role:** Creates a new MAC-to-location association in the EVPN fabric.
- **Examples:** The same host disconnects from VTEP-1 and connects to VTEP-2.

---  

### 3. MAC Mobility Advertisement (Step 3)  
- **Function:** The new PE advertises the MAC address using an EVPN Route Type 2 (MAC/IP Advertisement Route), including a MAC Mobility Extended Community when applicable.
- **Role:** Communicates the updated MAC location and uses a sequence number to help determine which advertisement represents the latest mobility event.
- **Examples:** VTEP-2 advertises the MAC with a higher MAC Mobility sequence number than the previous advertisement.

---  

### 4. Forwarding Table Update (Step 4)  
- **Function:** Other PE routers process the competing advertisements and update their MAC forwarding entries according to EVPN mobility rules.
- **Role:** Ensures traffic is directed toward the currently valid location of the MAC address.
- **Examples:** VTEP-1 withdraws or replaces its stale MAC route, while remote VTEPs update their forwarding information toward VTEP-2.

---  

## Key Features  
- **Sequence Number:** Helps distinguish newer MAC location advertisements from older ones.
- **Route Type 2:** Carries MAC address reachability information across the EVPN control plane.
- **Mobility Detection:** Helps the fabric recognize when a MAC address appears at a new location.
- **Duplicate-MAC Detection:** Can identify suspicious or repeated MAC movement patterns.
- **Control-Plane Synchronization:** Distributes updated MAC reachability information through MP-BGP EVPN.

---  

## Why It Matters  
- **VM Migration:** Supports virtual machines moving between servers or data-center locations.
- **Accurate Forwarding:** Reduces the risk of traffic being sent toward an outdated MAC location.
- **Network Stability:** Helps prevent stale MAC entries from persisting across the EVPN fabric.
- **Data-Center Mobility:** Enables endpoint movement without requiring manual MAC-table updates on every device.

---  

## Quick Recap (Mnemonic)  
- **L → M → A → U**
  - **Learning → Movement → Advertisement → Update**

---  


# THANK YOU!  
# ~ **V1NNN22**