# Disclaimer: Perform all steps at your own risk!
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
