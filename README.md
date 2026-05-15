# Pico Setup & ELF Flashing Guide

## Step 1: Switch to Root User
sudo su -

## Step 2: Download Pico Setup Script
wget https://raw.githubusercontent.com/raspberrypi/pico-setup/master/pico_setup.sh

## Step 3: Make Script Executable
chmod +x pico_setup.sh

## Step 4: Run Setup Script
./pico_setup.sh

## Step 5: Reboot System
sudo reboot

## Step 6: Flash ELF File Using OpenOCD
openocd -f interface/raspberrypi-swd.cfg -f target/rp2040.cfg -c "program /home/rpi/PicoBiosPostCodeReader1.elf verify reset exit"
