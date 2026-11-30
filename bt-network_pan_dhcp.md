# [!CAUTION]
# **Network Configuration Notice**
# 
# Following these steps modifies your system's network settings, routing, or firewall rules.
# 
# * **Connectivity Loss:** Incorrectly applying network changes can disrupt your connection or lock you out of remote/headless systems (e.g., over SSH). Keep a local console available or schedule a fallback reboot when testing changes remotely.
# * **Security Exposure:** Opening ports, disabling firewall rules, or bridging interfaces can expose your device or local network to unauthorized traffic. Review your security rules before deploying to production.
# * **IP Conflicts & Disruption:** Ensure custom IP addresses, subnets, and DHCP settings do not conflict with existing devices on your network.
# * **Authorized Use Only:** Only apply these configurations on networks and systems you own or have explicit permission to manage.

Assumption: Server and clients are in br/edr mode and already paired and trusted.

----------------------------------
network plan=

<internet>

    ||
    
router_ip=10.0.0.1/24

(( wifi_dhcp_ip ))

Cachyos_server_wlan0
forward internet from wlan0 to bridge-device
cachyos_server_bluetooth_ip=10.0.1.1/28 brd 10.0.1.15

(( bluetooth_dhcp_ip ))

cachyos_client_bluetooth_ip_address_range=10.0.1.2/28-10.0.1.8/28

----------------------------------

Setup=

1. On server:

sudo pacman -Syu --needed bluez-tools dnsmasq nftables --noconfirm
sudo rfkill unblock bluetooth
bluetoothctl power on
sudo systemctl restart systemd-networkd bluetooth
sudo ip link add name z type bridge
sudo ip addr add 10.0.1.1/28 broadcast 10.0.1.15 dev z
sudo ip link set dev z up
sudo sysctl -w net.ipv4.ip_forward=1
# -only uncomment if you know what you're doing- sudo nft flush ruleset
sudo nft add table ip nat
sudo nft add chain ip nat postrouting '{ type nat hook postrouting priority srcnat; }'
sudo nft add rule ip nat postrouting oifname "wlan0" masquerade
sudo nft add table ip filter
sudo nft add chain ip filter forward '{ type filter hook forward priority filter; }'
sudo nft add rule ip filter forward iifname "z" oifname "wlan0" accept
sudo nft add rule ip filter forward iifname "wlan0" oifname "z" ct state established,related accept
sudo bt-network -s nap z &
printf "interface=z\nbind-interfaces\ndhcp-range=10.0.1.2,10.0.1.8,255.255.255.240,86400s\nserver=8.8.8.8\n" | sudo tee /etc/dnsmasq.conf
sudo systemctl restart dnsmasq

2.  On client 1:

sudo rfkill unblock bluetooth
bluetoothctl power off
bluetoothctl power on
# 50_5A_65_A6_7B_0E==pan-server-bluetooth-mac-address. adapt to your specific address.
dbus-send --system --type=method_call --print-reply --dest=org.bluez /org/bluez/hci0/dev_50_5A_65_A6_7B_0E org.bluez.Network1.Connect string:"nap"
sudo udhcpc -i bnep0

3. On server:

(optional) Kill bt-network, after all clients are connected. The hotspot will continue to work.
