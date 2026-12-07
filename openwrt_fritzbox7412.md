# [!WARNING]
# *Disclaimer: Proceed at Your Own Risk**
# 
# Flashing custom firmware or modifying device software carries inherent risks, including permanent hardware damage ("bricking"), data loss, and voiding your manufacturer's warranty.
# 
# * **No Warranty:** All guides, scripts, and files in this repository are provided **"AS IS"** without warranty of any kind, express or implied.
# * **User Responsibility:** You are solely responsible for verifying file compatibility, checking hashes/checksums, and backing up your data before proceeding.
# * **No Liability:** The authors and contributors shall not be held liable for any direct, indirect, or incidental damages resulting from the use or misuse of this information.
# * **Legal & Regulatory Compliance:** Ensure that modifying your device complies with your local laws and wireless regulations.

In this guide we will install Openwrt on a fritzbox7412 with vdsl2 vectoring support on a Deutsche Telekom consumer DSL.

Hardware setup

1 Cachyos Linux PC --- Ethernet cable --- 2.FritzBox 7412

Software setup:

Cachyos Linux

sudo pacman -Suy --needed python3 ncftp openssh
mkdir -p ~/fritzbox_7412/openwrt/setup/
wget -P ~/fritzbox_7412/openwrt/setup/ https://github.com/openwrt/openwrt/blob/30ee31918a1b48dac524b3e8eaa5a4fdbe15dd62/scripts/flashing/eva_ramboot.py
chmod +x ~/fritzbox_7412/openwrt/setup/eva_ramboot.py
# following steps: current release= openwrt 25.12.6. Most likely needs to be adjusted for future releases.
wget -P ~/fritzbox_7412/openwrt/setup/ https://downloads.openwrt.org/releases/25.12.6/targets/lantiq/xrx200/openwrt-25.12.6-lantiq-xrx200-avm_fritz7412-initramfs-kernel.bin
wget -P ~/fritzbox_7412/openwrt/setup/ https://downloads.openwrt.org/releases/25.12.6/targets/lantiq/xrx200/openwrt-25.12.6-lantiq-xrx200-avm_fritz7412-squashfs-sysupgrade.bin
~/fritzbox_7412/openwrt/setup/
# rename initramfs.bin and squashfs.bin
cp openwrt-25.12.6-lantiq-xrx200-avm_fritz7412-initramfs-kernel.bin openwrt-lantiq-xrx200-avm_fritz7412-initramfs-kernel.bin
cp openwrt-25.12.6-lantiq-xrx200-avm_fritz7412-squashfs-sysupgrade.bin openwrt-lantiq-xrx200-avm_fritz7412-squashfs-sysupgrade.bin
# for vectoring support: file ~/fritzbox_7412/openwrt/setup/vr9-B-dsl.bin
# to get vr9-B-dsl.bin, refer to https://openwrt.org/toh/avm/avm_fritz_box_7412

------------------------

I. Installation

------------------------

A. 

# Change Linux ethernet IP into static 192.168.178.2 n your ethernet device enp* .change "enp4s0f3u1u4" to your device.
ip addr
sudo ip addr add 192.168.178.2/24 dev enp4s0f3u1u4
sudo ip link set enp4s0f3u1u4 up
ip addr

disconnect your fritzbox 7412 from power
reconnect your fritzbox 7412 to power

within 5 seconds. do the following:

In Linux terminal:

~/fritzbox_7412/openwrt/setup/eva_ramboot.py 192.168.178.1 ~/fritzbox_7412/openwrt/setup/openwrt-lantiq-xrx200-avm_fritz7412-initramfs-kernel.bin

# Change Linux ethernet IP into static 192.168.1.2
sudo ip addr del 192.168.178.2/24 dev enp4s0f3u1u4
sudo ip addr add 192.168.1.2/24 dev enp4s0f3u1u4
sudo ip link set enp4s0f3u1u4 up
ip addr

# In a web browser, open 192.168.1.1 to open the luci web interface -> no password needs to be set, just enter.

Go to System -> Backup / Flash Firmware -> Flash image ->  Browse -> Navigate to "~/fritzbox_7412/openwrt/setup/openwrt-lantiq-xrx200-avm_fritz7412-squashfs-sysupgrade.bin" image and perform upload.

# ssh method:

# copy persistent squashfs to router
scp -O ~/fritzbox_7412/openwrt/setup/openwrt-lantiq-xrx200-avm_fritz7412-squashfs-sysupgrade.bin "root@192.168.1.1:/tmp"
exit
# connect to router
ssh root@192.168.1.1
# in root shell, perform persistent installation.
sysupgrade -n -v /tmp/openwrt-lantiq-xrx200-avm_fritz7412-squashfs-sysupgrade.bin

------------------------

B. If the persistent Installation fails:

# Change Linux ethernet IP into static 192.168.178.2
sudo ip addr del 192.168.1.2/24 dev enp4s0f3u1u4
sudo ip addr add 192.168.178.2/24 dev enp4s0f3u1u4
sudo ip link set enp4s0f3u1u4 up
ip addr

disconnect your fritzbox 7412 from power
reconnect your fritzbox 7412 to power

# within 5 seconds. do the following:

# login via Linux terminal:

ftp 192.168.178.1

Name: adam2
Password: adam2

quote SETENV linux_fs_start 0
quote REBOOT
quit

repeat the steps in A.

------------------------

II. Configuration (Telekom VDSL2-vectoring)

------------------------

A: Basic VDSL2 operation

Open LUCI by opening 192.168.1.1 in your browser

Network -> Interfaces -> Devices -> "Add device configuration" 

device type "VLAN (802.1q)"
VLAN ID "7"
base device "dsl0"
device name "dsl0.7"

Network -> Interfaces -> Interfaces -> edit "wan" interface

Device "dsl0.7"
PAP/CHAP username "Anschlusskennung#Zugangsnummer#Mitbenutzernummer@t-online.de"
PAP/CHAP password "Persönliches Kennwort"

B: Vectoring support:

# Open a shell:

scp -O ~/fritzbox_7412/openwrt/setup/vr9-B-dsl.bin "root@192.168.1.1:/lib/firmware"

Open LUCI by opening 192.168.1.1 in your browser

Network -> Interfaces -> DSL

Firmware File "/lib/firmware/vr9-B-dsl.bin"

------------------------

III. IPV6 support

Network -> Interfaces -> Add new interface

Protocol "DHCPv6 client"
Device "@wan"
Request IPv6-prefix "Automatic"

Interfaces -> wan6 -> Advanced Settings

IPv6 source routing -> enable
Delegate IPv6 prefixes -> enable
IPv6 assignment length -> 64
