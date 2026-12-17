---

# gNMI (gRPC Network Management Interface) in Networking  
~
## Written By: VINOD N. RATHOD.
~

## What is gNMI?

- **Definition:** gNMI is a network management protocol that allows administrators and automation systems to retrieve, modify, and monitor network device configurations and operational data.
- **Purpose:** It provides a standardized way to manage network devices programmatically using gRPC and structured data models such as YANG.
- **Analogy:** Imagine controlling multiple computers through one centralized dashboard instead of manually configuring each device.

---

## The 4 Core Steps of gNMI Operation

### 1. Connection Establishment (Step 1)
- **Function:** A management client establishes a gRPC connection with a network device.
- **Role:** The client authenticates with the device and establishes a secure communication channel, commonly using TLS.
- **Examples:** A network automation controller connects to a router's gNMI server.

---

### 2. Configuration Retrieval (Step 2)
- **Function:** The client requests configuration or operational data from the device.
- **Role:** The gNMI `Get` operation retrieves structured information using paths defined by the device's data model.
- **Examples:** An administrator retrieves interface names, IP addresses, and operational status.

---

### 3. Configuration Modification (Step 3)
- **Function:** The client modifies device configuration through gNMI.
- **Role:** The `Set` operation supports creating, updating, or deleting configuration data.
- **Examples:** A controller updates an interface description or changes a routing configuration.

---

### 4. Continuous Monitoring (Step 4)
- **Function:** The client subscribes to device data using the gNMI `Subscribe` operation.
- **Role:** The device streams updates to the client based on the selected subscription mode.
- **Examples:** A monitoring platform receives interface traffic statistics and operational status updates continuously.

---

## Key Features

- **gRPC Communication:** Uses gRPC for efficient client-server communication.
- **YANG Data Models:** Commonly uses YANG-modeled paths to represent device data.
- **Get and Set Operations:** Supports retrieving and modifying device information.
- **Streaming Telemetry:** Delivers continuous updates without relying only on periodic polling.
- **Secure Transport:** Supports TLS-based secure communication.
- **Vendor-Neutral Management:** Helps manage devices from different vendors when they implement compatible models and features.

---

## Why It Matters

- **Network Automation:** Reduces manual configuration tasks.
- **Real-Time Visibility:** Provides continuous access to network operational data.
- **Scalable Monitoring:** Helps monitor large networks through structured telemetry.
- **Operational Efficiency:** Makes configuration and monitoring easier to integrate with automation platforms.

---

## Quick Recap (Mnemonic)

- **C → G → S → M**
  - **Connect → Get → Set → Monitor**

---

# THANK YOU!
# ~ **V1NNN22**