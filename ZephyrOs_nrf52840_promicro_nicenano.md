# [!WARNING]
# *Disclaimer: Proceed at Your Own Risk**
# 
# Flashing custom firmware or modifying device software carries inherent risks, including permanent hardware damage ("bricking"), data loss, and voiding your manufacturer's warranty.
# 
# * **No Warranty:** All guides, scripts, and files in this repository are provided **"AS IS"** without warranty of any kind, express or implied.
# * **User Responsibility:** You are solely responsible for verifying file compatibility, checking hashes/checksums, and backing up your data before proceeding.
# * **No Liability:** The authors and contributors shall not be held liable for any direct, indirect, or incidental damages resulting from the use or misuse of this information.
# * **Legal & Regulatory Compliance:** Ensure that modifying your device complies with your local laws and wireless regulations.

# In this guide we will create a bluetooth low energy network usb adapter in order to connect to a RFC7668 6lowpan ipv6 network. I'm using Cachyos.
# Hardware = ZephyrOS_nrf52840_promicro_nicenano.
# OS = ZephyrOS

# run in fish:
sudo pacman -S --needed git cmake ninja gperf ccache dfu-util dtc wget python-pip python-setuptools python-wheel xz file make paru
paru -S --needed python-west --noconfirm
python3 -m venv ~/zephyr-env
source ~/zephyr-env/bin/activate.fish
west init ~/zephyrproject
cd ~/zephyrproject
west update
west zephyr-export
pip install -r ~/zephyrproject/zephyr/scripts/requirements.txt
west sdk install -t arm-zephyr-eabi
rm -rf build/ ~/.cache/zephyr
west build -p auto -b promicro_nrf52840/nrf52840/uf2 zephyr/samples/bluetooth/hci_usb

# Connect the ZephyrOS_nrf52840_promicro_nicenano to your CachyOS Device using USB
# Connect Pins RST (Reset) and GND (Ground) or, if available, press the Reset button twice in <0.5s timeframe to enter the bootloader.
# As soon as the Bootloader gets active, the Status-LED pulses red.
# Use "lsusb" to check for the NICENANO device.
# to flash:
cp ~/zephyrproject/build/zephyr/zephyr.uf2 /run/media/$USER/NICENANO/
# Your nrf52840_promicro_nicenano can now be used as a bluetooth low energy network usb adapter.
