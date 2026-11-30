# [!CAUTION]
# **Network Configuration Notice**
# 
# Following these steps modifies your system's network settings, routing, or firewall rules.
# 
# * **Connectivity Loss:** Incorrectly applying network changes can disrupt your connection or lock you out of remote/headless systems (e.g., over SSH). Keep a local console available or schedule a fallback reboot when testing changes remotely.
# * **Security Exposure:** Opening ports, disabling firewall rules, or bridging interfaces can expose your device or local network to unauthorized traffic. Review your security rules before deploying to production.
# * **IP Conflicts & Disruption:** Ensure custom IP addresses, subnets, and DHCP settings do not conflict with existing devices on your network.
# * **Authorized Use Only:** Only apply these configurations on networks and systems you own or have explicit permission to manage.

Network Overview
____________________________

Ubuntu server

WireGuard_VPN_IP 10.0.1.1/32

----------------------------

OpenWrt-DSL-Router:

----------------------------

Android client

WireGuard_VPN_IP 10.0.1.2/32
____________________________

# 0. Create Traffic Rule on OpenWrt-DSL-Router:

# Navigate to Network → Firewall → Traffic Rules.
# Add a new rule:

uci add firewall rule # =cfg0e92bd
uci set firewall.@rule[-1].src='wan'
uci set firewall.@rule[-1].dest='lan'
uci set firewall.@rule[-1].name='wireguard'
uci add_list firewall.@rule[-1].proto='udp'
uci add_list firewall.@rule[-1].dest_ip='ubuntu_server_global_iPv6_address'
uci set firewall.@rule[-1].dest_port='51820'
uci set firewall.@rule[-1].target='ACCEPT'

# 1. Installation

# a) Ubuntu

sudo apt update
sudo apt install wireguard qrencode -y

# b) Android 

Install wireguard via PlayStore or the wireguard apk.
	
# 2. Enable IPv6 Forwarding in Ubuntu:

echo "net.ipv6.conf.all.forwarding=1" | sudo tee /etc/sysctl.d/99-wireguard-ipv6.conf
sudo sysctl -p /etc/sysctl.d/99-wireguard-ipv6.conf

# 3. Key generation:

sudo -s && cd /etc/wireguard && umask 077

# Server keys

wg genkey | tee /etc/wireguard/server_private.key | wg pubkey > /etc/wireguard/server_public.key

# Client keys

wg genkey | tee /etc/wireguard/client_private.key | wg pubkey > /etc/wireguard/client_public.key

exit

# view keys

sudo cat /etc/wireguard/server_private.key
sudo cat /etc/wireguard/client_public.key

# 4. Create Server Configuration

sudo nano /etc/wireguard/wg0.conf

---------------------------------------------

[Interface]
PrivateKey=<Contents of server_private.key>
Address=10.0.1.1/32
ListenPort=51820
[Peer]
PublicKey=<Contents of client_public.key>
AllowedIPs=10.0.1.2/32

---------------------------------------------

5. Allow WireGuard through Ubuntu firewall (if UFW is enabled)
sudo ufw allow 51820/udp
sudo ufw allow proto ipv6-icmp
sudo ufw route allow in on wg0 out on wg0

# Start the interface:

sudo wg-quick up wg0

6. Generate the Android QR Code

sudo cat /etc/wireguard/client_private.key
sudo cat /etc/wireguard/server_public.key

# Instead of typing the config on Android, we create a temporary file on Ubuntu and scan it.
nano ~/client.conf

---------------------------------------------

[Interface]
PrivateKey=<Contents of client_private.key>
Address=10.0.1.2/32
MTU=1280
[Peer]
PublicKey=<Contents of server_public.key>
Endpoint=[ubuntu_server_global_iPv6_address]:51820
AllowedIPs=10.0.1.1/32
PersistentKeepalive=25

---------------------------------------------

7. Create the qr code:

qrencode -o ~/wireguard_qr.png < ~/client.conf
qrencode -t ansiutf8 < ~/client.conf

5. Finalize on Android

    Open the WireGuard App.

    Tap the + button and select Scan from QR code.

    Scan the code displayed on your Ubuntu terminal.

    Give the tunnel the name "wg0" and toggle it on.

6. Testing the Connection

    From Android (Termux):

    ping 10.0.1.1

    From Ubuntu:

    ping 10.0.1.2
