# Build Guide

This is the build guide for hammer40 - 40% Wireless Ortholinear Keyboard

![hammer40_top](https://github.com/user-attachments/assets/bef4a74a-2288-4313-9e2a-a6953ba2c3bd)

## Parts

## Introduction

Here is an overview of where and on which side each component needs to be soldered (click on the image to see a larger version).

Schematics - pdf link\
PCB - pdf link

## Diodes

The diodes need to be soldered on the top, at the middle of the PCB. Check the diode for the line. Put the (diode) line facing toward the arrow.

<div align="center">
<img alt="diodes" src="https://github.com/keeb-it/build-guides/assets/24727447/6f7e7335-168d-4a46-9a90-11022a7964df" />
</div>

Apply a small amount of solder on one pad.

Then place the diode on the pads and reheat the solder to secure the diode. Use tweezers to hold the diode to prevent it from jumping around.

Now solder the second pad.

## Shift Registers

> Hand soldering [SO16-sized](https://toshiba.semicon-storage.com/ap-en/semiconductor/design-development/package/detail.SO16.html) components is very tricky. If you are not comfortable, please get help from someone who is experienced in soldering.

Apply solder to pads that are at the end, either at the top or bottom.

Reheat the solder, and carefully place the shift register; aligning all the legs with the solder pads.

## Capacitors and Resistors

## Hotswap sockets

> TIP: You can skip this if you want to test the board first.

You can apply the same technique as used for the diodes: Apply some solder on one of the pads first.

Then place the switch socket. Be careful to not cover the middle hole while placing the socket otherwise, the switches won't go in.

Reheat the previously applied solder. Apply some pressure with a pair of tweezers to make sure the socket is fully seated.

Now solder the second pad.

## Power Switch 

## Reset Button

Note about the bottom pad

## Pin Sockets

## MCU Pins

wired - xiao nrf52840

wireless - xiao rp2040

## Battery pads

## Rotary Encoder

Insert the rotary encoder in the middle. Make sure the set of pins is in the correct position.

Solder the 5 pins.

Optionally, bend the stabilizer pins.

## Cleaning

You can use an old toothbrush and some isopropanol to clean it from flux residues.

## Firmware

Now the PCB is ready. You can flash the firmware to test the PCB and see if anything is wrong.

Wired - [QMK](https://github.com/keeb-it/qmk_firmware/tree/hammer40/keyboards/keebit/hammer40) or Vial\
Wireless - [ZMK](https://github.com/keeb-it/zmk-config-hammer40/) 

## Case and Plate

## Final Build