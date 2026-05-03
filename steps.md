# AlmaLinux Rack Server Setup Tutorial

This tutorial shows how to set up a rack server from the moment you turn it on until you can log in remotely using SSH from Windows PowerShell.

Target setup:

```text
ISP/ONU → Router → Switch → Rack Server → AlmaLinux → SSH Remote Login
```

---

## 1. Connect the Server

Connect the following:

```text
1. Power cable
2. LAN cable from router/switch to server
3. Monitor
4. Keyboard
5. Mouse, optional
```

Recommended office network structure:

```text
ISP/ONU
↓
Router
↓
Switch
↓
Rack Server
```

Then press the server power button.

---

## 2. Enter BIOS or Boot Menu

When the server starts, press the correct key.

Common keys:

```text
Dell: F2 for BIOS, F11/F12 for Boot Menu
HP: F9 for Boot Menu, F10 for BIOS
Lenovo: F1/F12
Supermicro: DEL for BIOS, F11 for Boot Menu
```

Inside BIOS, check:

```text
Boot Mode: UEFI
Virtualization: Enabled
Network Adapter: Enabled
Date/Time: Correct
Storage/RAID: Detected
```

Save and exit.

---

## 3. Prepare AlmaLinux Bootable USB

On your Windows PC:

1. Download **AlmaLinux 9 DVD ISO**.
2. Install **Rufus**.
3. Insert an 8GB or larger USB pendrive.
4. Open Rufus.
5. Select the AlmaLinux ISO.
6. Use this setting:

```text
Partition scheme: GPT
Target system: UEFI
```

7. Click **Start**.
8. After completion, plug the USB into the rack server.

---

## 4. Boot from USB

Restart the server and open the Boot Menu.

Common boot keys:

```text
Dell: F11/F12
HP: F9
Lenovo: F12
Supermicro: F11
```

Select the USB drive.

Choose:

```text
Install AlmaLinux
```

---

## 5. Install AlmaLinux

Inside the AlmaLinux installer, configure the following.

### Language

Choose:

```text
English
```

### Installation Destination

Select your main disk or RAID volume.

For first setup, choose:

```text
Automatic Partitioning
```

### Software Selection

Choose:

```text
Minimal Install
```

Do not select Desktop/GUI unless you really need it.

### Network and Hostname

Turn ON Ethernet.

For office/internal use, use:

```text
office-server.sitechai.local
```

For hosting/cPanel use, use a proper hostname like:

```text
server1.sitechai.com
```

### Root Password

Set a strong root password.

### Create Admin User

Create a normal admin user:

```text
Username: admin
Make this user administrator: Yes
```

Then click:

```text
Begin Installation
```

After installation finishes, remove the USB and reboot.

---

## 6. Login After Reboot

After reboot, log in locally using:

```text
Username: root
Password: your root password
```

Or:

```text
Username: admin
Password: your admin password
```

Check the OS version:

```bash
cat /etc/os-release
```

---

## 7. Update the Server

Run:

```bash
dnf update -y
```

Then reboot:

```bash
reboot
```

After reboot, log in again.

---

## 8. Check Server IP Address

Run:

```bash
ip a
```

Look for an IP address like:

```text
192.168.0.105
```

or:

```text
192.168.10.10
```

From your Windows PC, open PowerShell and test:

```powershell
ping SERVER-IP
```

Example:

```powershell
ping 192.168.10.10
```

If ping works, your PC can reach the server inside your office network.

---

## 9. Set Static IP

A server should use a static IP, not a changing/dynamic IP.

Example IP plan:

```text
Router: 192.168.10.1
Server: 192.168.10.10
Subnet: /24
DNS: 1.1.1.1, 8.8.8.8
```

Check the network connection name:

```bash
nmcli con show
```

Example connection name:

```text
Wired connection 1
```

Set static IP:

```bash
nmcli con mod "Wired connection 1" ipv4.addresses 192.168.10.10/24
nmcli con mod "Wired connection 1" ipv4.gateway 192.168.10.1
nmcli con mod "Wired connection 1" ipv4.dns "1.1.1.1 8.8.8.8"
nmcli con mod "Wired connection 1" ipv4.method manual
nmcli con up "Wired connection 1"
```

Replace:

```text
Wired connection 1 = your actual connection name
192.168.10.10 = your server IP
192.168.10.1 = your router IP
```

Test internet:

```bash
ping 1.1.1.1
ping google.com
```

Press `CTRL + C` to stop ping.

---

## 10. Enable SSH

Install and enable SSH:

```bash
dnf install openssh-server -y
systemctl enable --now sshd
systemctl status sshd
```

Enable firewall and allow SSH:

```bash
systemctl enable --now firewalld
firewall-cmd --permanent --add-service=ssh
firewall-cmd --reload
```

---

## 11. Login from Windows PowerShell

On your Windows PC, open PowerShell.

Login as root:

```powershell
ssh root@SERVER-IP
```

Example:

```powershell
ssh root@192.168.10.10
```

Or login as admin:

```powershell
ssh admin@192.168.10.10
```

Now your terminal should look like a normal remote Linux server terminal.

---

## 12. Secure SSH Login

Do not use root for daily SSH login.

Create an admin user if you did not create one during installation:

```bash
adduser admin
passwd admin
usermod -aG wheel admin
```

Open a new PowerShell window and test admin login:

```powershell
ssh admin@SERVER-IP
```

Example:

```powershell
ssh admin@192.168.10.10
```

After confirming admin login works, disable root SSH login.

Edit SSH config:

```bash
nano /etc/ssh/sshd_config
```

Find or add this line:

```text
PermitRootLogin no
```

Keep password login enabled for now:

```text
PasswordAuthentication yes
```

Restart SSH:

```bash
systemctl restart sshd
```

From now on, log in as admin:

```powershell
ssh admin@SERVER-IP
```

Then become root when needed:

```bash
sudo su -
```

---

## 13. Install Basic Server Tools

Run:

```bash
dnf install -y nano wget curl htop net-tools unzip tar bind-utils epel-release
```

These tools are useful for server management.

---

## 14. Install Fail2Ban

Install Fail2Ban:

```bash
dnf install -y fail2ban
systemctl enable --now fail2ban
fail2ban-client status
```

Fail2Ban helps block repeated failed SSH login attempts.

---

## 15. Optional: Change SSH Port

Only do this after admin SSH login works.

Edit SSH config:

```bash
nano /etc/ssh/sshd_config
```

Set:

```text
Port 2222
PermitRootLogin no
```

Allow the new SSH port in firewall:

```bash
firewall-cmd --permanent --add-port=2222/tcp
firewall-cmd --reload
systemctl restart sshd
```

Now connect using:

```powershell
ssh admin@SERVER-IP -p 2222
```

Example:

```powershell
ssh admin@192.168.10.10 -p 2222
```

Do not close your old SSH session until the new port works.

---

## 16. Setup Remote Access from Outside Office

For office servers, the safest remote access method is VPN/Tailscale/WireGuard.

Recommended structure:

```text
Your Laptop → Tailscale/WireGuard → Office Server
```

Install Tailscale:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up
```

After login, Tailscale will give your server a private IP like:

```text
100.x.x.x
```

Then connect from outside office:

```powershell
ssh admin@100.x.x.x
```

Avoid exposing SSH directly to the public internet unless you properly secure it.

---

## 17. Check Hardware and Resources

Check disk:

```bash
df -h
lsblk
```

Check RAM:

```bash
free -h
```

Check CPU:

```bash
lscpu
```

Check running services:

```bash
systemctl status
```

Check network:

```bash
ip a
```

---

## 18. Final Roadmap

Follow this order:

```text
1. Connect power, LAN, monitor, and keyboard
2. Turn on server
3. Enter BIOS and check disks/network/virtualization
4. Create AlmaLinux bootable USB
5. Boot from USB
6. Install AlmaLinux Minimal
7. Set hostname and root/admin password
8. Reboot
9. Login locally
10. Update system
11. Check IP address
12. Set static IP
13. Enable SSH
14. Login from Windows PowerShell
15. Create/test admin user
16. Disable root SSH login
17. Enable firewall
18. Install Fail2Ban
19. Setup Tailscale/WireGuard for outside access
```

Your first success target:

```powershell
ssh admin@192.168.10.10
```

For outside office access, your safer target:

```powershell
ssh admin@100.x.x.x
```

---

## Important Security Notes

Do not expose these directly to the public internet:

```text
Proxmox panel
SSH root login
RDP
IPMI/iDRAC/iLO
Router admin panel
```

For remote management, use:

```text
Tailscale
WireGuard VPN
ZeroTier
Cloudflare Tunnel for web panels only
```
