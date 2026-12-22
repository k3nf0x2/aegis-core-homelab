# Hardware Specs

## Machine: MSI Sword 15 A11UC [V01D]

### RAM: 24 GB (23.7 GB usable)

### Core: 11th Gen Intel Core i7-11800H

### GPU: 4 GB

### Disk space 424 GB free disk space

### Windows: 11 Pro 26H2

---

# Project Aegis-Core — Network Topology (Phase 1)

## Topology Diagram

```mermaid
flowchart TB
    subgraph Host["Host: V01D (Windows 11 Pro + WSL)"]
        VSCode["VS Code / Git / Notion"]
        WSL["WSL2 (Ansible / Python / Qiskit)"]
    end

    subgraph Internet["External / Updates Only"]
        ISP["Home ISP / Repos"]
    end

    subgraph AegisNet["VirtualBox NAT Network: Aegis-Net (10.10.10.0/24, DHCP Off)"]
        GW["NAT Gateway (.1)"]
        DC["aegis-dc01 (.10)<br/>AD DS / DNS / DHCP"]
        LIN["aegis-lin01 (.20)<br/>AlmaLinux/RHEL: LVM/RAID, LAMP"]
        MON["aegis-mon01 (.30)<br/>Nagios / Grafana / Logs"]
        SEC["aegis-sec01 (.40)<br/>Kali / Purple Team Testing"]
    end

    WSL -->|SSH / Ansible| LIN
    VSCode -->|git push| ISP
    GW <--> ISP
    DC --- GW
    LIN --- GW
    MON --- GW
    SEC --- GW
    LIN -->|DNS queries| DC
    MON -->|DNS queries| DC
    SEC -->|DNS queries| DC

```

---

## Addressing & Trust Boundaries

| Node           | Role                              | Static IP     | Subnet / Gateway | DNS Server    | Status        |
| :------------- | :-------------------------------- | :------------ | :--------------- | :------------ | :------------ |
| `Aegis-Net GW` | VirtualBox NAT Gateway            | `10.10.10.1`  | `10.10.10.0/24`  | Upstream      | Planned       |
| `aegis-dc01`   | Windows Server AD DS & DNS        | `10.10.10.10` | GW `10.10.10.1`  | `127.0.0.1`   | Planned       |
| `aegis-lin01`  | RHEL/Alma Storage + Web + Ansible | `10.10.10.20` | GW `10.10.10.1`  | `10.10.10.10` | Building next |
| `aegis-mon01`  | Nagios, Grafana, Centralized Logs | `10.10.10.30` | GW `10.10.10.1`  | `10.10.10.10` | Planned       |
| `aegis-sec01`  | Purple/Red Team Validation        | `10.10.10.40` | GW `10.10.10.1`  | `10.10.10.10` | Planned       |

---

### Design Notes

- Isolation: Keep lab traffic on 10.10.10.0/24 instead of bridging directly to your home LAN.

- Identity dependency: Once aegis-dc01 is up, Linux and monitoring nodes point DNS to 10.10.10.10 for internal name resolution.

- Change log: Update node statuses from Planned to Active as each VM is verified.

---
