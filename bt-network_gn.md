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

cachyos_server_bluetooth_ip=10.0.1.1/28 brd 10.0.1.15

(( bluetooth_static_ip ))

cachyos_client_bluetooth_ip_address_range=10.0.1.2/28-10.0.1.8/28

----------------------------------

1. On server:

sudo systemctl enable --now systemd-networkd
sudo systemctl restart systemd-networkd
sudo systemctl enable --now bluetooth
sudo rfkill unblock bluetooth
bluetoothctl power on
sudo ip link del z
sudo ip link add z type bridge
sudo ip addr add 10.0.1.1/28 brd 10.0.1.15 dev z
sudo ip link set z up
sudo bt-network -s gn z &

2.  On client 1:

sudo rfkill unblock bluetooth
bluetoothctl power off
bluetoothctl power on
# 50_5A_65_A6_7B_0E==pan-server-bluetooth-mac-address. adapt to your specific address.
dbus-send --system --type=method_call --print-reply --dest=org.bluez /org/bluez/hci0/dev_50_5A_65_A6_7B_0E org.bluez.Network1.Connect string:"gn"
# new device is not always "bnep0". run "ip link" and adapt the following commands according to your specific device name.
sudo ip addr add 10.0.1.2/28 dev bnep0

3. On server:

(optional) Kill bt-network, after all clients are connected. The hotspot will continue to work.
