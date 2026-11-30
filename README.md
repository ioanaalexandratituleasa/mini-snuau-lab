# Mini Integrated Emergency Dispatch System (Mini-SNUAU)

Welcome to my portfolio repository for the Mini-SNUAU emergency dispatch system! Rather than storing isolated commands, this repository is organized around **progressive architectural milestones** to document the end-to-end design, implementation, and deployment of an integrated emergency dispatch infrastructure.

---



##  Repository Structure & Documentation

Each phase in this repository is documented as a comprehensive engineering log, featuring:
* **System Architecture & Objectives:** High-level overview of design requirements and protocols.
* **CLI & Configuration Reference:** Clean, commented command snippets and verification steps.
* **Database Models & Schemas:** Relational tables, keys, and deployment scripts.
* **Troubleshooting & Lessons Learned:** Real-world error resolution (e.g., terminal echo recovery, storage locks).

---

## Tools & Technologies
* **Virtualization & OS:** Oracle VirtualBox, Ubuntu Server (LTS)
* **Database Backend:** MariaDB (SQL)
* **Networking & Diagnostics:** `ip a`, `hostname -I`, `net-tools`, `ss -tuln`, `ufw`
* **Version Control:** Git & GitHub

---

##  Phase 1: Linux Server Administration & CLI Reference

### System Preparation & Package Management (`Linux-ubuntu`)
```bash
# Update local package index and upgrade installed system packages
sudo apt update && sudo apt upgrade -y

# Install essential utilities for networking, diagnostics, firewall, and version control
sudo apt install curl net-tools git ufw -y
```

### Network Interface Verification
```bash
# Display the primary IPv4 address assigned to the virtual machine
hostname -I

# View all active network interfaces, MAC addresses, and IP configurations
ip a

# Check active network connections and listening ports
ss -tuln
```

### Service Management (`systemd`)
```bash
# Check the active status of a system daemon (e.g., MariaDB)
sudo systemctl status mariadb

# Restart a service after configuration changes
sudo systemctl restart mariadb
```

---

##  Phase 2: Relational Database Design & SQL Reference

### Database Schema (`schema.sql`)
```sql
-- Subscribers table (simulating 112 caller geolocation data)
CREATE TABLE abonati (
    numar_telefon VARCHAR(20) PRIMARY KEY,
    nume_prenume VARCHAR(100) NOT NULL,
    adresa_gps VARCHAR(150),
    judet VARCHAR(50)
);

-- Incoming emergency incidents log table
CREATE TABLE incidente (
    id_incident INT AUTO_INCREMENT PRIMARY KEY,
    numar_apelant VARCHAR(20),
    tip_urgenta VARCHAR(50), -- e.g., Police, Ambulance, Fire Department
    descriere TEXT,
    status_transmitere VARCHAR(30) DEFAULT 'Sent',
    data_ora TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Deployment & Schema Import Commands
```bash
# Install MariaDB Server on Ubuntu
sudo apt install mariadb-server -y

# Create the dedicated project database
sudo mysql -e "CREATE DATABASE snuau_db;"

# Import the SQL schema from the local repository directory
sudo mysql -e "USE snuau_db; SOURCE ~/mini-snuau-lab/database/schema.sql;"

# Verify that the tables were successfully created
sudo mysql -e "SHOW TABLES FROM snuau_db;"
```

---

## Troubleshooting & Engineering Notes

* **Terminal Echo Loss (`reset`):** During CLI administration, interrupting password prompts or shell states can disable character echo (typed commands become invisible). Running `reset` (or `stty echo`) reinitializes the virtual terminal state and restores normal input visibility without affecting existing files or running processes.
* **Installer Storage Lock (`subiquity` / `curtin`):** If the Ubuntu Server installer stalls during virtual disk partitioning, recreating the virtual disk cleanly and ensuring unattended installation options are correctly configured resolves I/O mount hangs.
* **Account Recovery (`GRUB Recovery Mode`):** Lost credentials on lab VMs can be recovered by booting into `Advanced options for Ubuntu -> (recovery mode) -> root shell`, inspecting `/etc/passwd`, and provisioning a new sudo-enabled administrative account.
