To manually run unattended upgrades

## Step 1: Stop and Disable Automated Triggers

1. Stop and disable the systemd service:

`sudo systemctl disable --now unattended-upgrades.service`

2. Disable the APT periodic configuration:
   Open the auto-upgrade configuration file:

`sudo vim /etc/apt/apt.conf.d/20auto-upgrades`

Modify the values to "0" to stop background download and installation cycles:

```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "0";
```
(Note: Keeping Update-Package-Lists at "1" ensures your local cache stays fresh, which speeds up your manual intervention windows). [2, 3, 4, 5, 6]

------------------------------
## Step 2: Manually Run and Test Security Upgrades
Once automated tasks are deactivated, the binary can be triggered interactively.

* To simulate the execution (Dry Run):
  Always perform a dry run first to see exactly which security patches will be targeted without applying changes.

`sudo unattended-upgrade --dry-run --debug`

* To execute the security upgrades live:

`sudo unattended-upgrade -v`


------------------------------
## Step 3: Scale and Automate Server Selection
Running this manually on individual machines defeats the purpose of managing multiple servers. Use orchestration tools to run these manual checks selectively.
## Option A: Centralized control via Ansible [9]
Using an [Ansible playbook](https://patchmon.net/blog/complete-guide-linux-patch-management) allows you to target specific server groups (e.g., staging vs. production) precisely when you choose. [9]

```
---
- name: Selective Security Patching
  hosts: production_web_servers
  become: yes
  tasks:
    - name: Run apt update
      apt:
      update_cache: yes

    - name: Execute Unattended Upgrades manually
      command: unattended-upgrade -v
      register: upgrade_output

    - name: Show what was patched
      debug:
      var: upgrade_output.stdout_lines
```

## Option B: Bulk Execution via SSH Loop
If you do not use a configuration management tool, utilize a simple bash wrapper loop from your local management terminal:

``
for server in ://example.com ://example.com ://example.com; do
echo "=== Patching $server ==="
ssh -t user@$server "sudo apt-get update && sudo unattended-upgrade -v"done
``
## Summary of Benefits
By shifting to this strategy, unattended-upgrade functions simply as a localized "security-only package filter." You get the exact same precision security updates that Ubuntu/Debian configure out of the box, but you dictate the exact execution window. [10, 11]
Would you like help setting up Ansible inventories to group your servers by environment, or would you like to configure unattended-upgrades to automatically reboot only when your manual run completes?

---------------------------------------------------------

The file /etc/apt/apt.conf.d/20auto-upgrades is a configuration file used by the APT package manager to control the timing and behavior of background package updates and upgrades. It translates systemd timer events into specific actions for the apt-daily and apt-daily-upgrade scripts. [1, 2, 3, 4]
## File Prefix Meaning

* /etc/apt/apt.conf.d/: The directory where configuration snippets for APT are stored.
* 20: The number prefix determines evaluation order. Lower numbers run first, and higher numbers override previous settings. [5, 6]

------------------------------
## Core Configuration Directives
A standard file typically contains two primary variables:

APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";

## 1. APT::Periodic::Update-Package-Lists [7]

* Purpose: Controls how often the system refreshes its local index of available software packages. [8]
* Mechanism: Runs the equivalent of apt-get update in the background.
* Values:
* "1" = Update the package list every day.
    * "7" = Update the package list once a week.
    * "0" = Disable automatic background index updates entirely. [9, 10, 11, 12, 13]

## 2. APT::Periodic::Unattended-Upgrade

* Purpose: Controls how often the system automatically installs available security and software patches. [14, 15]
* Mechanism: Triggers the unattended-upgrade script using the rules defined in /etc/apt/apt.conf.d/50unattended-upgrades. [16, 17]
* Values:
* "1" = Automatically install patches every day.
    * "0" = Never install patches automatically. [18, 19, 20]

------------------------------
## Additional Optional Directives
You can expand this file manually to add more granular background tasks: [21]

* APT::Periodic::Download-Upgradeable-Packages "1";
* Downloads new package .deb files to the local cache (/var/cache/apt/archives) as soon as they are found, but does not install them. This speeds up eventual manual installations. [22, 23, 24, 25]
* APT::Periodic::AutocleanInterval "7";
* Removes downloaded package files that can no longer be downloaded (outdated versions) from the local storage cache once every 7 days to save disk space. [26, 27, 28, 29, 30]

## Summary of Impact
When you set APT::Periodic::Unattended-Upgrade "0";, you tell the operating system to stop modifying its own software packages in the background. The system will still know what updates are available (if Update-Package-Lists is "1"), but it will wait indefinitely for a human administrator to manually trigger the installations. [31, 32]
Would you like to know how to configure this file to download packages silently so they are ready for your manual installation window, or would you like to explore how to view the logs of past automatic runs?
