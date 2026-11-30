# [!CAUTION]
# **Network Configuration Notice**
# 
# Following these steps modifies your system's network settings, routing, or firewall rules.
# 
# * **Connectivity Loss:** Incorrectly applying network changes can disrupt your connection or lock you out of remote/headless systems (e.g., over SSH). Keep a local console available or schedule a fallback reboot when testing changes remotely.
# * **Security Exposure:** Opening ports, disabling firewall rules, or bridging interfaces can expose your device or local network to unauthorized traffic. Review your security rules before deploying to production.
# * **IP Conflicts & Disruption:** Ensure custom IP addresses, subnets, and DHCP settings do not conflict with existing devices on your network.
# * **Authorized Use Only:** Only apply these configurations on networks and systems you own or have explicit permission to manage.


# RFC_7668_6lowpan

# linux_example_server_random_mac=DE:B2:A0:03:23:BC

# Network topology:

linux server <ble_ipv6> linux client

# Prerequisites:

# All Linux kernels are compiled with 6lowpan module
# All devices
# ...support bluetooth le with IPSP profile
# ...have to be paired and trusted.
# ...have bluetooth powered on.

# 0. -Attention-
# It is important that all clients specify, whether the server's MAC is public or random.
# To check on server, run on server terminal:
# bluetoothctl show | grep -E "(random)"
# if it prints "Controller DE:B2:A0:03:23:BC (random)"
# do
# on client terminal "printf "connect DE:B2:A0:03:23:BC 2\n" | sudo tee /sys/kernel/debug/bluetooth/6lowpan_control"
# else
# on client terminal "printf "connect DE:B2:A0:03:23:BC 1\n" | sudo tee /sys/kernel/debug/bluetooth/6lowpan_control"

# 1. linux server

# in terminal:

sudo rfkill unblock bluetooth
sudo modprobe bluetooth_6lowpan
printf "1\n" | sudo tee /sys/kernel/debug/bluetooth/6lowpan_enable
{printf "discoverable-timeout 0\ndiscoverable on\nmenu advertise\nclear\nuuids 0x1820\ndiscoverable on\nback\nadvertise on\n"
sleep infinity} | sudo bluetoothctl
# keep terminal window open


# 2. linux client

# in terminal:

sudo rfkill unblock bluetooth
sudo modprobe bluetooth_6lowpan
echo 1 | sudo tee /sys/kernel/debug/bluetooth/6lowpan_enable
# Check 0.-Attention- before continuing
printf "connect DE:B2:A0:03:23:BC 2\n" | sudo tee /sys/kernel/debug/bluetooth/6lowpan_control
sleep 5
ping -6 -c 2 -I bt0 ff02::1
