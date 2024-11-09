This is the build guide for acorn pro ‐ 40% Wireless Split Keyboard (Modified Corne v3)!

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

<h4 id="soldering-technique" href="#soldering-technique" >Steps</h4>

1. Apply solder to one of the diode's pads on the PCB.

2. Hold the diode in the correct orientation with the tweezers. Heat the soldered pad, and place the diode firmly on the solder pad so that the pad and leg are welded together.

> TIP = If solder is sticking to the iron or not flowing properly, then put a small amount of flux over the pad to remove oxidation and prevent it from further oxidation.

3. Make sure the diode is sitting flushed on the PCB; if not then gently press the diode with a tweezer to heat the pad to make it go flush.

4. Repeat the soldering with the other pad/leg.

5. Finally complete soldering all the diodes. 42 diodes in total.

### Hotswap Sockets

PCB supports both MX and Choc hotswap sockets so you can choose either but it is possible to solder both types of sockets on the same PCB.

### Power Switch

The power switch is located adjacent to nice!view headers. Pulling the switch handle down will power it ON.

| Without Switch | With Switch |
|---|---|
| ![image](https://github.com/user-attachments/assets/19b56040-f2f0-4077-8d27-40dca7c5cb09) | ![image](https://github.com/user-attachments/assets/cb11b39b-45fb-4961-a2cd-6491ff367758) |

### nice!view/OLED Headers

### TRRS Connector

### Reset Switch

### MCU

# Firmware
