# Zabbix — VMware Aria Operations (vROps) Accurate VM Memory Monitoring

[![Zabbix](https://img.shields.io/badge/Zabbix-7.0%20%7C%207.x%20%7C%208.0-red.svg)](https://www.zabbix.com/)
[![VMware Aria Operations](https://img.shields.io/badge/VMware-Aria%20Operations%20%2F%20vROps-blue.svg)](https://www.vmware.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

> 🇮🇷 **مستندات فارسی:** [README.fa.md](./README.fa.md)

A lightweight, **agentless Zabbix template** that collects **true OS-level VM memory usage** (matching Linux `htop`/`top` and Windows Task Manager **"In Use"**) directly from the **VMware Aria Operations (vROps) Suite API** using a native Zabbix JavaScript `SCRIPT` item — **zero external scripts, zero Zabbix agents required**.

> 📊 **Companion Grafana Dashboard:** Designed to power the **Better Edition** of [`grafana-zabbix-vcenter-folder-dashboard`](https://github.com/AmirHesamNiami/grafana-zabbix-vcenter-folder-dashboard).


![Accurate VM Memory via VMware Aria Operations for Zabbix](./docs/images/banner.jpg)

---

## Why Use Aria Operations Instead of Default vCenter Memory Metrics?

Zabbix's built-in `VMware Guest` template pulls two memory metrics from vCenter — neither of which matches what sysadmins see inside the guest OS:
- **`Guest memory usage` (Active Memory):** Only reflects memory touched in the last ~20 seconds. A VM using 90% RAM in `htop` can show 12% in vCenter.
- **`Host memory usage` (Consumed Memory):** Reflects high-water-mark pages allocated on ESXi (including OS page cache). A VM using 25% RAM can show 95% consumed.

**VMware Aria Operations** exposes `guest|mem.needed_latest` (via VMware Tools), which accurately tracks **real guest memory in use** (excluding reclaimable OS cache, matching `htop` / Task Manager).

---

## What This Template Collects

| Item Name | Zabbix Key | Type | Units | Tag |
| :--- | :--- | :--- | :--- | :--- |
| **Aria Memory Raw** | `aria.vm.memory.raw[{$VMWARE.VM.UUID}]` | Script (Master) | JSON | `component: raw` |
| **Used Memory In GB** | `aria.vm.memory.needed-htop[{$VMWARE.VM.UUID}]` | Dependent | `B` | `component: memory` |
| **Used Memory In Percent** | `aria.vm.memory.used.percent[{$VMWARE.VM.UUID}]` | Dependent | `%` | `component: memory` |

- Automatically acquires a `vRealizeOpsToken` via `/suite-api/api/auth/token/acquire`, queries `/suite-api/api/resources/.../stats/latest`, and cleanly releases the token in a `finally` block (`/suite-api/api/auth/token/release`) to prevent session leaks.
- Graceful metric fallback order: `guest|mem.needed_latest` → `guest|needed_memory` → `guest|used_memory`.

---

## Prerequisites

1. **Zabbix `7.0+`** (works on `7.0`, `7.2`, `7.4`, and `8.0`) with VMware discovery (`VMware Guest` template).
2. **VMware Aria Operations (vROps)** reachable over HTTPS from your Zabbix Server or Proxy.
3. A **read-only Aria Operations user** with Suite API read permissions.
4. **VMware Tools** running inside your VMs (required by Aria Operations to collect `guest|mem.needed_latest`).

---

## Installation & Quick Start

1. **Import the Template:**
   - In Zabbix, go to **Data collection → Templates → Import**.
   - Upload [`zabbix/zbx-template-aria-operations-vm-memory.yaml`](./zabbix/zbx-template-aria-operations-vm-memory.yaml).
2. **Configure Template or Global Macros:**
   Set these 4 macros (at Global level or on the template):

   | Macro | Example Value | Description |
   | :--- | :--- | :--- |
   | `{$ARIA.URL}` | `https://aria-ops.example.com` | Base URL of your Aria Operations instance |
   | `{$ARIA.USER}` | `zabbix-readonly` | Read-only Suite API username |
   | `{$ARIA.PASS}` | *(Secret Text)* | Password for the read-only user |
   | `{$ARIA.AUTH}` | `Local` | Authentication source (`Local` or your AD/LDAP source name) |

3. **Link to Your VMware Guest Template (or VM Host Prototype):**
   - Link **`VMware Aria Operations VM Memory Add-on`** to your `VMware Guest` template (or directly inside your `VMware VM discovery` host prototype).
4. **Verify:**
   - Check **Monitoring → Latest data** for any discovered VM to see `Used Memory In GB` and `Used Memory In Percent` populating automatically.

---

## Using with Grafana

Once linked, these exact item names (`Used Memory In GB` and `Used Memory In Percent`) plug directly into the **Better Edition** of:
👉 [AmirHesamNiami/grafana-zabbix-vcenter-folder-dashboard](https://github.com/AmirHesamNiami/grafana-zabbix-vcenter-folder-dashboard)

---

## License

Licensed under the **MIT License** — see [LICENSE](./LICENSE).
**Author:** [AmirhesamNiami](https://github.com/AmirHesamNiami)
