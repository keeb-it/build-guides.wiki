This is the build guide for **acorn pro** ‐ 40% Wireless Split Keyboard (Modified Corne v3)!

# Parts

### Required

The following are the parts required for building the PCB:

| **Name**               | **Type**                                | **Quantity** | **Remarks**                           | Sourcing |
|------------------------|-----------------------------------------|--------------|---------------------------------------|----------|
| Main PCB               |                                         | 2            |                                       |
| MCU Board              | Any promicro pinout compatible board    | 2            | [List of mcu supported by ZMK](https://zmk.dev/docs/hardware#pro_micro) | India |
| MCU Sockets            | PinSocket 13 Pin 2.54mm Pitch           | 2            | More details on [nrfmicro wiki](https://github.com/joric/nrfmicro/wiki/Sockets#machine-pin-socket) | [India](https://www.sunrom.com/p/254mm-40x1-female-socket-strip-machine-round-pins) |
| MCU Header Pins        | PinHeader 13 Pin 2.54mm Pitch           | 2            | 23-Gauge Brass Wire, Cut in the length of 7-8mm. More details on [nrfmicro wiki](https://github.com/joric/nrfmicro/wiki/Sockets#machine-pin-socket) | [India](https://amzn.in/d/88rN1Pm) | 
| Diodes                 | 1N4148 SOD-123                          | 42           |                                       | India [1](https://ifuturetech.org/product/1n4148-1n4148ws-t4-1n4148w-smd-0805-sod-323-in4148-0805-sod323-switching-diode/), [2](https://sharvielectronics.com/product/1n4148w-t4-high-speed-fast-switching-diode-sod-123-package/) |
| Hotswap Sockets        | MX or Choc                              | 42           |                                       | India (MX [1](https://stackskb.com/store/gateron-hotswap-sockets/), [2](https://meckeys.com/shop/accessories/keyboard-accessories/key-switches/kailh-hot-swap-socket/) \| [Choc](https://neomacro.in/products/kailh-choc-pg1350-hot-swap-sockets)) |
| Reset Switch           | B3U-1000P-B                             | 2            |                                       | [India](https://www.ktron.in/product/3x4x2mm-smd-tactile-switch) |
| TRRS Connector         | PJ-320A                                 | 2            |                                       | [India](https://www.ktron.in/product/3-5mm-audio-jack-trrs-audio-jack-smd) |
| Power Switch           | PCM12 SPDT Mini Slide Switch            | 2            |                                       | [India](https://sharvielectronics.com/product/mini-slide-switch-7pin-smd-2-positions-h1-5mm-1p2t-spdt/) |
| JST Connector          | JST 2Pin Pitch 2.00mm Horizontal/Angled | 2            |                                       | [India](https://www.sunrom.com/p/2-pin-jst-ph-20mm-through-hole-header-horizontal-right-angle-side-entry) |
| Battery                | 3.7v Lithium Polymer with Protection    | 2            |                                       | India |


The following are the parts required for assembling the board:

| **Name**               | **Type**                                | **Quantity** | **Remarks**                           | Sourcing |
|------------------------|-----------------------------------------|--------------|---------------------------------------|----------|
| Case                   | 3D Printed                              | 2            | Get 3D models from [here](https://www.printables.com/model/1041511-wireless-corne-case-mx-and-low-profile) |
| Spacers                | M2 8-10mm                               | 42           | For case                              |          |
| Spacers                | M2 10mm                                 | 4            | For MCU/OLED Cover                    |          |
| Screws                 | M2 6mm                                  | 28           |                                       |          |
| MCU/OLED Covers        | Acrylic/3D Printed                      | 2            |                                       |          |
| Switches               | MX or Choc Compatible                   | 42           |                                       |          |
| Keycaps                | MX or Choc Profile                      | 42           |                                       |          |

### Optional

The following are the optional parts that you can add to enhance the board:

| **Name**               | **Type**                                | **Quantity** | **Remarks**                           | Sourcing |
|------------------------|-----------------------------------------|--------------|---------------------------------------|----------|
| OLED Sockets           | PinSocket 5 Pin 2.54mm Pitch            | 1            |                                       | [India](https://www.sunrom.com/p/254mm-40x1-female-socket-strip-machine-round-pins) |
| (Optional) Pull-Up Resistors | 2k-2.2k 0805                            | 2            |                                       | [India](https://www.ktron.in/product/resistor-2k2-ohms-1-1-8w-smd-0805) |

# Assembly

| Left | Right |
|---|---|
| ![PCB Left Side](https://github.com/user-attachments/assets/22f98ed5-6431-4092-95ec-072e0c8e5dc1) | ![image](https://github.com/user-attachments/assets/3ab773f4-6316-4d62-8ecd-e4fa28f9e817) |

> tl;dr - Watch [this video](https://youtu.be/cLz7wpwAEoI?t=111&si=Fss1k_BZ17_MtEnE) to know how to solder diodes and hotswap sockets and skip to the [next section](#power-switch)

### Diodes

> TIP = To solder [SMD diodes](https://www.diodes.com/assets/Datasheets/BAV16W_1N4148W.pdf), fine-tip tweezers are recommended as diodes are very small in size.

The diode has specific markings to indicate its orientation. The side with the `|` mark must be aligned with the `▷∣` mark on the PCB. 

| Without Diode | With Diode |
|---|---|
| ![image](https://github.com/user-attachments/assets/30d24cb0-7f87-4b31-80cf-8bedcc638b9c) | ![image](https://github.com/user-attachments/assets/9ac42326-639a-4542-b8ed-61653750cfc6) |

<a id="soldering-steps" href="#" />

#### Steps

1. Diodes need to go onto the backside. 
2. Apply solder to one of the diode's pads on the PCB.

![IMG_20241128_174557](https://github.com/user-attachments/assets/36543824-9a09-49e6-9975-c2d7080b2d86)

3. Hold the diode in the correct orientation with the tweezers. Heat the soldered pad, and place the diode firmly on the solder pad so that the pad and leg are welded together.

> TIP = If solder is sticking to the iron or not flowing properly, then put a small amount of flux over the pad to remove oxidation and prevent it from further oxidation.

![IMG_20241201_135703](https://github.com/user-attachments/assets/f5fa5ce5-9c7f-4e45-9d71-ceb55729b80d)

4. Make sure the diode is sitting flush on the PCB; if not, gently press it with a tweezer and heat the pad to make it go flush.
5. Repeat the soldering with the other pad/leg.

![image](https://github.com/user-attachments/assets/930458d6-1c33-4756-8189-cf3680315cfa)

6. Finally complete soldering all the diodes. 42 diodes in total.

### MCU & Socket

| Without MCU | With MCU |
|---|---|
|   |   |

> Before soldering, decide how you want your MCU to be mounted i.e., face-up or face-down. Check the following image to get the idea.\
> **For the sake of build steps, I'll proceed with face-up MCU**.

![mcu-solder-orientation](https://github.com/user-attachments/assets/7a4122db-ff8c-431d-8758-db6cf6027142)

#### Steps

##### **Sockets**

1. Start with soldering all the jumper pads on the backside.

![IMG_20241128_183738](https://github.com/user-attachments/assets/4aa5c27e-2d7d-4bdf-aa39-14235b33ffa9)

2. Place the _2.54mm pitch 5-pin_ socket header and tape it down.

![IMG_20241128_195513](https://github.com/user-attachments/assets/e1634d24-5c93-44ff-9862-2d7629d3193c)

3. Solder the pins coming out from the back.

![IMG_20241128_195756](https://github.com/user-attachments/assets/d96d1f58-29b4-4c4b-b8bb-09b4b566a0e8)

4. Repeat the same with the other side and the other half.

![IMG_20241128_200236](https://github.com/user-attachments/assets/02ac9d01-ac3b-46dd-b662-d13e4c869a11)

##### **MCU**

1. Put Kapton Tape over sockets. _It will prevent solder from seeping through holes and preventing MCU from permanently soldered to sockets_.

![IMG_20241207_162625](https://github.com/user-attachments/assets/0443911f-4726-4a2d-ac25-ee09dce97005)

2. Prepare your pin (headers). _I am using 23 Gauge (0.61mm) brass wire, cut into 7-8mm length_.

| ![IMG_20241207_162849](https://github.com/user-attachments/assets/88660c39-8ce1-42b7-b1df-5073fcfc41d8) | ![IMG_20241207_163343](https://github.com/user-attachments/assets/5f4976c4-db03-4262-8d47-f12495bd561e) |
|-----|-----|

3. Insert the pins into sockets.

![IMG_20241207_210449](https://github.com/user-attachments/assets/93f43a0d-5d1f-49ea-88d1-b32c3d3a3d56)

4. Place the MCU over pins. Make sure the pins are aligned with GPIO holes.

![IMG_20241207_210421](https://github.com/user-attachments/assets/3adf6f8a-e59d-4b02-9e5c-a3aaa583787f)

5. Finally solder the pins coming out. Make sure to prevent any shorts.

![IMG_20241207_174405](https://github.com/user-attachments/assets/a7442053-e789-4785-8362-2acf570dfd86)

### Testing

At this point, our board is semi-functional, and we can test it to ensure that it is functional and everything is soldered correctly.

---

### Hotswap Sockets

The PCB supports MX and Choc hotswap sockets so you can choose either. However, it is possible to solder both types of sockets on the same PCB. MX sockets are north-facing and chocs are south-facing. Hotswap sockets need to go on the backside.

| Without Socket (MX) | With Socket (MX) |
|---|---|
| ![image](https://github.com/user-attachments/assets/6ffc975b-0c63-4143-b33d-28f8d7345f05) | ![image](https://github.com/user-attachments/assets/601a2181-9e29-4f11-89ed-31b95233e447) |

#### Steps

1. Apply solder to one of the (MX) socket's pads on the PCB.

![IMG_20241201_181411](https://github.com/user-attachments/assets/136962b5-3ebe-4773-9bbb-bc76009e42dd)

2. Place the socket and heat the soldered pad. _If needed press it down with the back side of tweezers_.

![IMG_20241201_175358](https://github.com/user-attachments/assets/958bcb05-fb93-49e9-9c16-76e9efa2688e)

3. Now solder the other socket pad.

![IMG_20241201_175528](https://github.com/user-attachments/assets/433e582a-ef22-4945-8fb4-3ca865f0fea9)

4. Repeat the above steps to solder all the hotswap sockets; 42 in total.

# TODO: explain jumper pad to switch between encoder and choc.

### Power Switch

The power switch is located adjacent to nice!view headers. Pulling the switch handle down will power it ON.

| Without Switch | With Switch |
|---|---|
| ![image](https://github.com/user-attachments/assets/19b56040-f2f0-4077-8d27-40dca7c5cb09) | ![image](https://github.com/user-attachments/assets/cb11b39b-45fb-4961-a2cd-6491ff367758) |

#### Steps

1. Apply solder to one of the 4 mounting pads on the side.

![IMG_20241128_192502](https://github.com/user-attachments/assets/0f11ae2f-1630-4596-abbc-48a011fe802b)

2. Place the switch in place, and heat the soldered pad to weld the pad and leg together.

![IMG_20241201_155003](https://github.com/user-attachments/assets/a0b905e1-eb16-4455-91b9-f5d01f620079)

2. Now solder the rest of the mounting legs and make sure the switch is flushed to the PCB.

![image](https://github.com/user-attachments/assets/57537cc3-d0df-4e80-9106-286cea6be8c0)

3. Finally solder the 3 contact legs for power on and off.

![IMG_20241128_193833](https://github.com/user-attachments/assets/771c2332-621d-464c-9470-2aed8553cf4d)

### nice!view/OLED Headers

The PCB has support for [basic I2C OLED display](https://www.aliexpress.com/item/32672229793.html) and [nice!view](https://nicekeyboards.com/nice-view/).

>  _OLED displays are the default_ due to the pinout on PCB being based on I2C but for nice!view, more firmware configuration is needed to change the I2C pinout to SPI.

| Without Socket Header | With Socket Header |
|---|---|
| ![image](https://github.com/user-attachments/assets/4f08f87d-6dd4-46e0-adee-4f316d1ba125) | ![image](https://github.com/user-attachments/assets/0313deff-ed3f-4845-a0c2-18ddf5884e71) |

#### Steps

1. Solder the 4 jumper pads on the back. _Above the 5 OLED pinouts_.

![IMG_20241128_190221](https://github.com/user-attachments/assets/0660dda6-d939-4a3c-abab-b3e2204e4222)

2. Place the _2.54mm pitch 5-pin_ socket header from the top and tape it using masking/painters/kapton tape.

![IMG_20241128_201151](https://github.com/user-attachments/assets/cc42e2db-9a42-4edb-a175-3111fac40798)

3. Now solder the header pins coming out from the back.

![IMG_20241128_201551](https://github.com/user-attachments/assets/4703e8a0-57c5-4c09-88b3-9a97423bcfd8)

4. Optionally, solder 2pcs 2k-2.2k R805 Resistors (those small black components below the header) if you want to use OLED. _Leave them if you want to use a nice!view_.

### TRRS Connector (Optional)

The PCB is designed with wireless connectivity in mind using [ZMK](https://zmk.dev/); however, it also supports wired-split (full-duplex) mode. If you want to use the board wirelessly, then jump to the [next section](#reset-switch).

| Without Connector | With Connector |
|---|---|
| ![image](https://github.com/user-attachments/assets/6cb07327-fe0a-4e26-b0f8-73e210625ca2) | ![image](https://github.com/user-attachments/assets/606de01b-4c95-4675-bdb5-3b913608360a) |

#### Steps

1. First we need to solder the RX-TX jumper pads on both halves.

- Solder the middle pad with the `RX` pad on the front side.

| Left Side (Front) | Right Side (Front) |
|---|---|
| ![image](https://github.com/user-attachments/assets/e2b435fe-50b6-41d9-9bd0-6349091cff29) | ![image](https://github.com/user-attachments/assets/36a0e582-f8a2-49a2-9dde-e79918b74e53) |
| ![IMG_20241201_133509](https://github.com/user-attachments/assets/f2ba8dc1-7554-4abd-80b9-76bdedf40715) | ![IMG_20241128_190329](https://github.com/user-attachments/assets/1e1e9a9b-e6af-403a-960b-412d2388df3c) |

- Solder the middle pad `TX` pads on the backside.

| Left Side (Back) | Right Side (Back) |
|---|---|
| ![image](https://github.com/user-attachments/assets/4b07bbf1-abae-4e31-bcaf-c3027fedc602) | ![image](https://github.com/user-attachments/assets/56504ef0-1128-401b-a944-d8dbb17fd6bd) |
| ![IMG_20241201_133534](https://github.com/user-attachments/assets/25ca2f78-de76-4334-b0ca-1adf2f2dc09b) | ![IMG_20241128_190436](https://github.com/user-attachments/assets/d3f660bb-57d0-4962-897d-9848a92ae26b) |

2. Place the TRRS connector on the front and tape it down.

![IMG_20241128_200438](https://github.com/user-attachments/assets/83881557-6a36-4f2b-858f-2919da284cc2)

3. Solder the 2 jumper pads on the back.

![IMG_20241201_165535](https://github.com/user-attachments/assets/4e5d5b03-7295-4ebf-9054-ea9d6f1821f6)

4. Finally, solder all the pins coming out from the back.

![IMG_20241201_170703](https://github.com/user-attachments/assets/db07933c-3392-4278-96a8-0fffe8848a7a)

### Reset Switch

| Without Reset Switch | With Reset Switch |
|---|---|
| ![image](https://github.com/user-attachments/assets/feca3177-7fde-47e1-ab86-30e3b8524290) | ![image](https://github.com/user-attachments/assets/9432acf1-1bde-4340-b1ca-2ca69be7f7f9) |

#### Steps

1. Apply solder to one of the pads.

![IMG_20241128_194227](https://github.com/user-attachments/assets/d10e15bb-08fd-4f34-a870-0bcbd8417d29)

2. Place the button and heat the soldered pad to weld the pad and leg together.

![IMG_20241201_134856](https://github.com/user-attachments/assets/2070c1b6-61b7-4f09-9063-2d643d715cdc)

3. Finally solder the other leg.

![IMG_20241128_194630](https://github.com/user-attachments/assets/8fe9d312-1b52-4af9-a411-44d1941bf754)

### JST Connector

| Without JST Connector | With JST Connector |
|---|---|
| ![image](https://github.com/user-attachments/assets/523d933e-9ac1-4722-8757-d5e27eb605ff) | ![image](https://github.com/user-attachments/assets/f47769b8-6786-4d88-b83e-52092e09c1bc) |

#### Steps

1. Place the _2mm Pitch JST connector_ from the bottom and tape it.

![IMG_20241128_201727](https://github.com/user-attachments/assets/64b6a534-cc8c-402b-9d22-cf693d4d495d)

2. Solder the 2 jumper pads on the top.

![IMG_20241201_171021](https://github.com/user-attachments/assets/49195ae1-34e2-42ca-8c06-43d2cfc4dcf1)

3. Finally, solder the legs.

![IMG_20241128_202016](https://github.com/user-attachments/assets/6aa00ed7-18b1-4c17-986b-296058137fc7)

### Encoders (Optional)

| Without Encoder | With Encoder |
|---|---|
|   |   |

#### Steps

1. Place the encoder in the place of inner-most thumb key.

2. Bend the support legs to make is stable while soldering.

3. Solder the 5 legs

4. Take a notice of jumper pads next to it; solder the middle pad with the pad marked as `E`.

# Firmware

You can find [ZMK](https://zmk.dev/) firmware [here](https://github.com/keeb-it/zmk-keyboards/tree/main/boards/shields/acorn)