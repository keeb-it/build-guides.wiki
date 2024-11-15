This is the build guide for **acorn pro** ‐ 40% Wireless Split Keyboard (Modified Corne v3)!

| **Designator**                                                                                          | **Footprint**                           | **Quantity** | **Value**           | **Notes** |
|---------------------------------------------------------------------------------------------------------|-----------------------------------------|--------------|---------------------|-----------------|
| BT1                                                                                                     | JST_PH_S2B-PH-K_1x02_P2.00mm_Horizontal | 1            | LiPo                |                 |
| D1, D10, D11, D12, D13, D14, D15, D16, D17, D18, D19, D2, D20, D21, D3, D4, D5, D6, D7, D8, D9          | Diode_SOD123                            | 21           | 1N4148              |                 |
| G1, G2                                                                                                  | corne-logo-horizontal                   | 2            | LOGO                |                 |
| H1, H2, H3, H4, H5, H6, H7                                                                              | M2_Spacer                               | 7            | M2                  |                 |
| H8, H9                                                                                                  | M2_Screw                                | 2            | M2                  |                 |
| J1                                                                                                      | PinSocket_1x05_P2.54mm_DoubleSided      | 1            | I2C/SPI             |                 |
| J2                                                                                                      | PJ-320A                                 | 1            | PJ320A              |                 |
| JP1, JP2, JP3, JP4, JP5, JP6, JP7, JP8                                                                  | Jumper                                  | 8            | SolderJumper_2_Open |                 |
| JP10                                                                                                    | Jumper                                  | 1            | +VBAT               |                 |
| JP11                                                                                                    | Jumper                                  | 1            | +GND                |                 |
| JP12                                                                                                    | Jumper                                  | 1            | -GND                |                 |
| JP13, JP9                                                                                               | Jumper3                                 | 2            | SolderJumper_3_Open |                 |
| JP14                                                                                                    | Jumper                                  | 1            | -VBAT               |                 |
| PWR1                                                                                                    | SW_SPDT_PCM12                           | 1            | PCM12               |                 |
| R1, R2                                                                                                  | R_0805_DoubleSided                      | 2            | 2k2                 |                 |
| RST1                                                                                                    | SW_SPST_B3U-1000P-B                     | 1            | B3U-1000P-B         |                 |
| SW1, SW10, SW11, SW12, SW13, SW14, SW15, SW16, SW17, SW18, SW2, SW20, SW3, SW4, SW5, SW6, SW7, SW8, SW9 | MX-Choc-Hotswap-1U-Reversible           | 19           | 1u                  |                 |
| SW19                                                                                                    | MX-Choc-Hotswap-1U-Reversible_Encoder   | 1            | 1u                  |                 |
| SW21                                                                                                    | MX-Choc-Hotswap-1.5U_Reversible         | 1            | 1.5u                |                 |


# Assembly

| Left | Right |
|---|---|
| ![PCB Left Side](https://github.com/user-attachments/assets/22f98ed5-6431-4092-95ec-072e0c8e5dc1) | ![image](https://github.com/user-attachments/assets/3ab773f4-6316-4d62-8ecd-e4fa28f9e817) |

> tl;dr - Watch [this video](https://youtu.be/cLz7wpwAEoI?t=111&si=Fss1k_BZ17_MtEnE) to know how to solder diodes and hotswap sockets and skip to the [next section](#power-switch)

### Diodes

> TIP = To solder [SMD diodes](https://www.diodes.com/assets/Datasheets/BAV16W_1N4148W.pdf), fine-tip tweezers are recommended as diodes are very small in size.

The diode has specific markings to indicate its orientation. The side with the `|` mark needs to be aligned with the `▷∣` mark on the PCB. 

| Without Diode | With Diode |
|---|---|
| ![image](https://github.com/user-attachments/assets/30d24cb0-7f87-4b31-80cf-8bedcc638b9c) | ![image](https://github.com/user-attachments/assets/9ac42326-639a-4542-b8ed-61653750cfc6) |

<a id="soldering-steps" href="#" />

#### Steps

1. Diodes need to go on to the back side. 
2. Apply solder to one of the diode's pads on the PCB.
3. Hold the diode in the correct orientation with the tweezers. Heat the soldered pad, and place the diode firmly on the solder pad so that the pad and leg are welded together.

> TIP = If solder is sticking to the iron or not flowing properly, then put a small amount of flux over the pad to remove oxidation and prevent it from further oxidation.

4. Make sure the diode is sitting flushed on the PCB; if not then gently press the diode with a tweezer to heat the pad to make it go flush.
5. Repeat the soldering with the other pad/leg.
6. Finally complete soldering all the diodes. 42 diodes in total.

### MCU

| Without MCU | With MCU |
|---|---|
|   |   |

> Before soldering, decide how you want your MCU to be mounted i.e., face-up or face-down. Check the following image to get the idea.\
> **For sake of build steps, I'll proceed with face-up MCU**.

| ![image](https://github.com/user-attachments/assets/7a4122db-ff8c-431d-8758-db6cf6027142) |
|---|

#### Steps

1. Start with soldering all the jumper pads on the back side.
2. Place the _2.54mm pitch 5-pin_ socket header and tape it down.
3. Solder the pins coming out from the back.
4. Repeat the same with other side.

### Testing

At this point our board is semi-functional, and we can test it to see if the board is functional and everything is soldered correctly.

---

### Hotswap Sockets

The PCB supports MX and Choc hotswap sockets so you can choose either. However, it is possible to solder both types of sockets on the same PCB. MX sockets are north-facing and chocs are south-facing. Hotswap sockets needs to go on the back side.

| Without Socket (MX) | With Socket (MX) |
|---|---|
| ![image](https://github.com/user-attachments/assets/6ffc975b-0c63-4143-b33d-28f8d7345f05) | ![image](https://github.com/user-attachments/assets/601a2181-9e29-4f11-89ed-31b95233e447) |

> Repeat the [soldering steps](#soldering-steps) you learned from the previous section to solder all the hotswap sockets; 42 in total.

### Power Switch

The power switch is located adjacent to nice!view headers. Pulling the switch handle down will power it ON.

| Without Switch | With Switch |
|---|---|
| ![image](https://github.com/user-attachments/assets/19b56040-f2f0-4077-8d27-40dca7c5cb09) | ![image](https://github.com/user-attachments/assets/cb11b39b-45fb-4961-a2cd-6491ff367758) |

#### Steps

> Repeat the [soldering steps](#soldering-steps) you learned from the previous section. 

1. First solder one of the 4 mounting legs on the side to make it stable.
2. Then solder reset of the mounting legs. Make sure the switch is sitting flushed.
3. Finally solder the 3 contact legs for power on and off.

### nice!view/OLED Headers

The PCB has support for [basic I2C OLED display](https://www.aliexpress.com/item/32672229793.html) and [nice!view](https://nicekeyboards.com/nice-view/).

>  _OLED displays are the default_ due to the pinout on PCB being based on I2C but for nice!view, more firmware configuration is needed to change the I2C pinout to SPI.

| Without Socket Header | With Socket Header |
|---|---|
| ![image](https://github.com/user-attachments/assets/4f08f87d-6dd4-46e0-adee-4f316d1ba125) | ![image](https://github.com/user-attachments/assets/0313deff-ed3f-4845-a0c2-18ddf5884e71) |

#### Steps

1. First place the _2.54mm pitch 5-pin_ socket header from the top and tape it using masking/painters/kapton tape.
2. Solder the 4 jumper pads on the back; just above the pins. 
3. Now solder the header pins from the back.
4. Optionally, solder 2pcs 2k-2.2k R805 Resistors (those small black components below the header) if you want to use OLED. Leave them if you want to use nice!view.

### TRRS Connector

The PCB is designed with wireless connectivity in mind using [ZMK](https://zmk.dev/); however, it also supports wired-split (full-duplex) mode. If you want to use the board wirelessly, then jump to the [next section](#reset-switch).

| Without Connector | With Connector |
|---|---|
| ![image](https://github.com/user-attachments/assets/6cb07327-fe0a-4e26-b0f8-73e210625ca2) | ![image](https://github.com/user-attachments/assets/606de01b-4c95-4675-bdb5-3b913608360a) |

#### Steps

1. First we need to solder the RX-TX jumper pads on both halves.

- Solder the middle pad with `RX` pad on the front side.

| Left Side (Front) | Right Side (Front) |
|---|---|
| ![image](https://github.com/user-attachments/assets/e2b435fe-50b6-41d9-9bd0-6349091cff29) | ![image](https://github.com/user-attachments/assets/36a0e582-f8a2-49a2-9dde-e79918b74e53) |

- Then, solder the middle pad `TX` pads on the back side.

| Left Side (Back) | Right Side (Back) |
|---|---|
| ![image](https://github.com/user-attachments/assets/4b07bbf1-abae-4e31-bcaf-c3027fedc602) | ![image](https://github.com/user-attachments/assets/56504ef0-1128-401b-a944-d8dbb17fd6bd) |

2. Now place the TRRS connector and tape it down.
4. Solder the 2 jumper pads on the back, near the last pin.
3. Finally, solder all the pins coming out from the back.

| ![image](https://github.com/user-attachments/assets/251347c8-5fd8-41c6-b7ea-fc4eb27f0745) |
|---|

### Reset Switch

| Without Reset Switch | With Reset Switch |
|---|---|
| ![image](https://github.com/user-attachments/assets/feca3177-7fde-47e1-ab86-30e3b8524290) | ![image](https://github.com/user-attachments/assets/9432acf1-1bde-4340-b1ca-2ca69be7f7f9) |

### JST Connector

| Without JST Connector | With JST Connector |
|---|---|
| ![image](https://github.com/user-attachments/assets/523d933e-9ac1-4722-8757-d5e27eb605ff) | ![image](https://github.com/user-attachments/assets/f47769b8-6786-4d88-b83e-52092e09c1bc) |

#### Steps

1. Place the _2mm Pitch JST connector_ from the bottom and tape it.
2. Solder the pins coming from the other side.

| ![image](https://github.com/user-attachments/assets/35e79443-1801-4f95-bbff-4c6367f68b6f) |
|---|

3. Finally, solder the 2 jumper pads adjacent to the pins.

# Firmware

You can find [ZMK](https://zmk.dev/) firmware [here](https://github.com/keeb-it/zmk-keyboards/tree/main/boards/shields/acorn)