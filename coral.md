This is the build guide for Coral ‐ 60% Wired Split Keyboard.

![Coral | Split Keyboard powered by RP2040-Zero](https://github.com/keeb-it/build-guides/assets/24727447/d73eba98-1507-43d7-8015-42daecd5f762)

## Assembly

### Soldering

#### Diodes, HotSwap Sockets, etc.,

Most components i.e., diodes, hot-swap sockets, etc., come pre-solder except [rotary encoder](#rotary-encoder). So you don't have to worry about soldering all the components. If you want to learn how to solder, you can watch Joe Scotto's video on how to solder the usual keyboard components 
- https://youtu.be/cLz7wpwAEoI?si=Id4ThiuthMBdRIpq&t=68

#### Rotary Encoder

> **NOTE** - If your kit comes with a pre-solder rotary, then you can skip this step.


Rotary Encoder is an exception to pre-soldered components. To solder the rotary, insert three pins facing the right side and solder the pins on the back. _Keep in mind that for both halves you have to put three pins side facing the right_.

| Rotary placement | Soldering the pins |
| ---------------- | ------------------ |
| ![encoder-placement](https://github.com/keeb-it/build-guides/assets/24727447/5e28de09-27c5-4434-ac3f-9a0cfabf7d19) | ![encoder-soldering](https://github.com/keeb-it/build-guides/assets/24727447/8fc48710-7346-4964-b8bc-f5a45134f63b) |

### Case, Plate, and Cover

Starting with inserting the rp2040-zero microcontroller onto the pin socket. Carefully align all the pins on the socket holes then gently press on the controller to push it down. Make sure the controller's pins are inserted all the way down.

| Pin Sockets | Resting MCU |
| ---------------- | ------------------ |
| ![pin-sockets](https://github.com/keeb-it/build-guides/assets/24727447/63abfe02-1588-42a7-8ac8-64b751450377) | ![resting-mcu](https://github.com/keeb-it/build-guides/assets/24727447/f6933e3a-ea33-4a92-af00-93c01c9130be) |

Insert **11mm brass spacers** into the holes near the TRRS connector and tighten the nut from the back.

![acr-cover-spacers](https://github.com/keeb-it/build-guides/assets/24727447/04d150e6-d48b-40c4-b6c8-9b945cb0f025)

Now carefully put PCB inside the case. Make sure to align the screw pillars with holes. Optionally, you can also screw the PCB onto the case (highlighted in orange) but even if you skip it, it won't be an issue.

![pcb-case-screw](https://github.com/keeb-it/build-guides/assets/24727447/a629d0c1-4940-4c7f-9868-96b34b2cfa52)

> If you find it hard to put PCB inside the case, check whether any lump or string of plastic (see pic) is blocking it, and if yes, sand/cut it down. This generally happens with 3D-printed cases.
>
> ![270150954-e4236d5f-c916-4a1b-9ecb-40d64400b724](https://github.com/keeb-it/build-guides/assets/24727447/1f81d290-0b34-4266-bf16-067348672df8)


Now put the plate on the case; it will sit over the screw pillars. Make sure the screw holes align correctly. Screw the plate using **6mm M2 screws**. You will have to put a little force into the screw to make it go down because there are no threads inside the screw pillars. Make sure you are not putting too much force, thus breaking the pillars.

![plate-in-case](https://github.com/keeb-it/build-guides/assets/24727447/c7766695-36ed-4a8b-bfd0-1aef74be3d8e)

Align the holes of the acrylic cover with the brass spacers and screw them together with **8mm M2 screws** which came with brass spacers.

![acrylic-cover](https://github.com/keeb-it/build-guides/assets/24727447/8218e809-790d-435f-b0fa-92b8d425d897)

Finally, pop in all the switches, keycaps, and rotary knobs. Now you are good to go.

## Firmware

The board uses [Waveshare rp2040-zero](https://www.waveshare.com/wiki/RP2040-Zero) and runs on [QMK](https://docs.qmk.fm/#/). [Vial](https://get.vial.today/) support is also present. Firmware for QMK and Vial will be upstreamed soon, until then you can find the firmware in the below links

### QMK

https://github.com/keeb-it/qmk_firmware/tree/coral/keyboards/keebit/coral

### Vial

https://github.com/keeb-it/vial-qmk/tree/coral/keyboards/keebit/coral