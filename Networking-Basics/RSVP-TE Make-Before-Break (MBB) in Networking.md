---

# RSVP-TE Make-Before-Break (MBB) in Networking  
~
## Written By: VINOD N. RATHOD.  
~

## What is RSVP-TE Make-Before-Break?  
- **Definition:** Make-Before-Break (MBB) is a mechanism in RSVP-TE that establishes a new Label Switched Path (LSP) before removing the existing one.
- **Purpose:** Allows traffic to transition to a new path without unnecessarily interrupting active network communication.
- **Analogy:** Imagine building a new bridge alongside an existing bridge. Traffic moves to the new bridge only after it is ready, and then the old bridge is removed.

---  

## The 4 Core Steps of RSVP-TE MBB Operation  

### 1. Existing LSP Operation (Step 1)  
- **Function:** Traffic continues flowing through the currently established RSVP-TE LSP.
- **Role:** Maintains connectivity while a replacement path is being prepared.
- **Examples:** Router R1 forwards traffic through an existing LSP toward R5.

---  

### 2. New LSP Setup (Step 2)  
- **Function:** The ingress router initiates signaling to establish a new LSP with updated path requirements.
- **Role:** Creates an alternative path while keeping the original LSP operational.
- **Examples:** R1 signals a new path through R2 and R4 instead of the existing path through R2 and R3.

---  

### 3. New Path Confirmation (Step 3)  
- **Function:** The new LSP is established after the required resources and signaling procedures succeed.
- **Role:** Confirms that the replacement path is available before traffic is moved.
- **Examples:** R1 receives confirmation that the new LSP has been successfully established.

---  

### 4. Traffic Switching and Old LSP Removal (Step 4)  
- **Function:** Traffic is moved to the new LSP, and the old LSP is subsequently released.
- **Role:** Completes the transition while minimizing disruption to active traffic.
- **Examples:** R1 forwards traffic through R4 and then tears down the previous LSP through R3.

---  

## Key Features  
- **Minimal Disruption:** Helps maintain traffic forwarding during path changes.
- **Resource Reservation:** The new LSP must satisfy applicable bandwidth and admission-control requirements.
- **Path Optimization:** Supports changes to routing paths based on updated network conditions.
- **Continuous Connectivity:** Keeps the old LSP active while the replacement is being established.
- **Resource Management:** Releases the old LSP after the transition is completed.

---  

## Why It Matters  
- **High Availability:** Helps avoid unnecessary traffic interruption during LSP changes.
- **Traffic Engineering:** Allows networks to move traffic onto better or more suitable paths.
- **Network Maintenance:** Supports planned path changes during maintenance activities.
- **Performance Optimization:** Helps adapt traffic paths to changing network requirements.
- **Operational Reliability:** Reduces the risk associated with replacing active MPLS paths.

---  

## Quick Recap (Mnemonic)  
- **O → N → C → S**
  - **Old LSP Active → New LSP Setup → Confirmation → Switch and Release**

**Important Difference:**
- **Make-Before-Break:** Establishes the replacement LSP before removing the existing LSP.
- **Break-Before-Make:** Removes the existing path before establishing its replacement, potentially causing an interruption.

---  


# THANK YOU!  
# ~ **V1NNN22**