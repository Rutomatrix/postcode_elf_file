# Pico Setup & ELF Flashing Guide

## Connections:
- Connect a customized 3 pin cable in HAT 1 and the other end should be connectd in the RPI's 18,20,22 pins.
- Center pin is a GND and it should be connectd in 20th pin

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
