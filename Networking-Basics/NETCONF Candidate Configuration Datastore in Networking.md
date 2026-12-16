---

# NETCONF Candidate Configuration Datastore in Networking  
~
## Written By: VINOD N. RATHOD.
~

## What is NETCONF Candidate Datastore?

- **Definition:** The NETCONF Candidate Datastore is a configuration workspace that allows network administrators to prepare and modify device configurations before applying them to the active running configuration.
- **Purpose:** It helps administrators validate configuration changes and commit them safely, reducing the risk of accidental network disruption.
- **Analogy:** Imagine editing a document in draft mode. You can review and correct everything before publishing the final version.

---

## The 4 Core Steps of Candidate Datastore Operation

### 1. Configuration Retrieval (Step 1)
- **Function:** The administrator retrieves the existing device configuration.
- **Role:** NETCONF provides access to configuration datastores, including the running and candidate datastores when supported.
- **Examples:** An administrator retrieves the running configuration of a router before making changes.

---

### 2. Candidate Configuration Editing (Step 2)
- **Function:** The administrator modifies the candidate configuration.
- **Role:** Changes are stored in the candidate datastore without immediately affecting the active running configuration.
- **Examples:** An administrator changes an interface IP address in the candidate datastore.

---

### 3. Validation and Review (Step 3)
- **Function:** The administrator checks whether the candidate configuration is valid.
- **Role:** The device can validate configuration syntax, dependencies, and other supported constraints before deployment.
- **Examples:** The router checks whether the new interface configuration is acceptable.

---

### 4. Configuration Commit (Step 4)
- **Function:** The administrator commits the candidate configuration.
- **Role:** The device applies the candidate configuration to the running datastore.
- **Examples:** After successful validation, the administrator commits the changes and the new interface configuration becomes active.

---

## Key Features

- **Separate Workspace:** Candidate configuration is isolated from the active running configuration.
- **Configuration Validation:** Supports checking configuration before deployment.
- **Commit Operation:** Applies candidate changes to the running datastore.
- **Discard Changes:** Allows uncommitted modifications to be discarded.
- **Locking Support:** NETCONF provides datastore locking operations to help prevent conflicting changes.

---

## Why It Matters

- **Reduced Configuration Errors:** Changes can be reviewed before becoming active.
- **Safer Network Management:** Prevents incomplete candidate changes from immediately affecting live traffic.
- **Automation Support:** Enables configuration management through scripts and network automation tools.
- **Operational Control:** Makes complex configuration updates easier to manage.

---

## Quick Recap (Mnemonic)

- **R → E → V → C**
  - **Retrieve → Edit → Validate → Commit**

---

# THANK YOU!
# ~ **V1NNN22**