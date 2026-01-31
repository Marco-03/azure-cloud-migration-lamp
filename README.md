# Azure Cloud Infrastructure & WordPress Migration

**Project Type:** Cloud Infrastructure & Linux Administration
**Role:** Cloud Engineer
**Tech Stack:** Microsoft Azure (VM), Ubuntu Linux 22.04 LTS, LAMP Stack (Apache, MySQL, PHP), Bash Scripting.

## 📌 Project Overview
This project involved the architectural design and manual migration of a local WordPress application ("Laribeauty") to a self-managed cloud environment.

Unlike managed hosting solutions, this deployment was built on an unmanaged **Azure Virtual Machine (B2ats_v2)**, requiring full configuration of the Linux OS, web server, and database layer from scratch. The primary goal was to optimize a resource-constrained environment (1GB RAM) to handle a full database and web server stack without crashing.

![Dashboard Screenshot](Screenshot%202026-01-30%20235406.png)
*Figure 1: Provisioned Azure VM Infrastructure with Public IP configuration.*

---

## 🏗️ Architecture & Configuration
* **Compute:** Azure Standard B2ats_v2 (2 vCPUs, 1 GiB Memory).
* **OS:** Ubuntu Server 22.04 LTS.
* **Networking:** Configured Azure Network Security Groups (NSGs) to whitelist traffic on Ports 80 (HTTP), 443 (HTTPS), and 22 (SSH).
* **Web Stack:** Apache2, MySQL 8.0, PHP 8.1.

![Terminal Screenshot](Screenshot%202026-01-30%20235505.png)
*Figure 2: Managing Linux processes and resource load via Htop.*

---

## 🔧 Engineering Challenges & Solutions

### 1. The "OOM Kill" (Memory Resource Constraint)
**The Problem:** During the MySQL 8.0 installation, the system ran out of RAM (1GB limit), causing the Linux Kernel to invoke the *OOM Killer* (Out of Memory) and terminate the database installation process.

**The Solution:** I engineered a virtual memory solution by manually allocating a 2GB Swap file on the OS disk. This allowed the system to offload inactive memory pages to the disk, stabilizing the database installation.

**Code Snippet (Bash):**
```bash
# Verify memory status
free -h

# Allocate and enable 2GB Swap
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Persist changes in fstab
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

![Swap Memory Proof](Screenshot%202026-01-30%20235616.png)
*Figure 3: Successful Swap allocation (2.0Gi) preventing further OOM crashes.*

### 2. Automated Migration Failure & Recovery

The Problem: The automated migration script (installer.php) failed repeatedly due to timeouts and socket connectivity issues with the Azure database environment.

The Solution: I shifted to a manual deployment strategy:

    Manual Unzip: Extracted the archive via SSH using unzip.

    Database Import: Manually imported the SQL dump directly into MySQL CLI.

    Config Injection: Used sed to programmatically inject credentials into wp-config.php.

Code Snippet (Manual Import):
```bash

# Manual database import bypassing the GUI installer
sudo mysql salondb < /var/www/html/dup-installer/dup-database__*.sql

# Updating Site URL directly in the Database
sudo mysql -e "USE salondb; UPDATE wp_options SET option_value = '[http://74.161.33.1](http://74.161.33.1)' WHERE option_name IN ('siteurl', 'home');"
```

### 3. Apache Rewrites & Permalinks

The Problem: After migration, the homepage loaded, but all sub-pages returned 404 Not Found because the default Apache config blocked WordPress from managing its own URL structure.

The Solution: Enabled the mod_rewrite module and modified the global Apache configuration to allow .htaccess overrides.

Code Snippet:
```bash

sudo a2enmod rewrite
sudo sed -i '/<Directory \/var\/www\/>/,/<\/Directory>/ s/AllowOverride None/AllowOverride All/' /etc/apache2/apache2.conf
sudo service apache2 restart
```

## 🚀 Final Result

The application is now fully live and stable on the cloud infrastructure, with optimized memory management and secure SSH access.

![Final Website](Screenshot%202026-01-30%20235710.png)
*Figure 4: The production deployment of Laribeauty on Azure.*
