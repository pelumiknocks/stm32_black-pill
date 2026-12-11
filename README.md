# STM32F411 "Black Pill" Development Board (KiCad)

A 2-layer, 30 × 56 mm STM32F411CEU6 development board. I designed it from scratch in **KiCad 10**: schematic, layout and routing.
It follows the layout of the popular WeAct "Black Pill": USB-C power and programming, a 25 MHz crystal, SWD debug header, reset/boot buttons, a user LED on PC13 and two rows of breadboard-friendly pin headers.

I built it to learn PCB design starting with no electronics or KiCad background. The schematic, footprints, placement and routing were done by hand. I used an AI assistant as a tutor for explanations, design reviews and DRC debugging.

![3D view of the board](images/3d_view.png)

| Top view (3D) | Routing: top layer | Routing: bottom layer |
|---|---|---|
| ![Top view](images/3d_top.png) | ![Top copper](images/top_copper.png) | ![Bottom copper](images/bottom_copper.png) |

### Schematic

![Labelled schematic](images/schematic.png)

**Sections:**
1. USB-C input
2. CC pull-downs
3. 3.3 V regulator
4. Reset and BOOT0
5. 25 MHz crystal
6. Decoupling capacitors
7. STM32F411 MCU
8. Pin headers
9. SWD debug header
10. User LED

---

## Specifications

| Item | Value |
|---|---|
| MCU | STM32F411CEU6: Arm Cortex-M4F, 100 MHz, 512 KB Flash, 128 KB RAM, UFQFPN-48 |
| Clock | 25 MHz crystal (HSE), 3225 package, 2 × 15 pF load capacitors |
| Power input | USB-C 5 V (or 5 V pin on the header) |
| Regulator | AP2112K-3.3 LDO, 600 mA, 5 V → 3.3 V |
| USB | USB 2.0 Full-Speed device (PA11/PA12), with 5.1 kΩ CC pull-downs so USB-C chargers supply 5 V |
| Programming | USB DFU bootloader (BOOT0 button) **or** SWD (4-pin header) |
| User I/O | 27 GPIOs on two headers (J3: 20 pins, J4: 15 pins), 2.54 mm pitch |
| Buttons | RESET (NRST), BOOT0 |
| LED | User LED on PC13 (active-low) |
| Board | 30 × 56 mm, 2 layers, 0603 passives, GND pour on both layers |
| Design rules | 0.15 mm clearance, 0.2 mm signal tracks, 0.5 mm +5V tracks, 0.6/0.3 mm vias |
| Result | **DRC: 0 errors, 0 unconnected items** (6 cosmetic silkscreen warnings) |

---

## Block diagram

```mermaid
flowchart LR
    USB["USB-C (J1)<br/>5 V + D+/D-"] -->|+5V| LDO["AP2112K-3.3<br/>LDO (U1)"]
    LDO -->|+3V3| MCU["STM32F411CEU6<br/>(U2)"]
    USB -->|"USB_DP / USB_DM<br/>(PA12 / PA11)"| MCU
    XTAL["25 MHz crystal (Y1)"] -->|XIN / XOUT| MCU
    SWD["SWD header (J2)"] -->|SWDIO / SWCLK| MCU
    BTN["RESET + BOOT0<br/>buttons"] --> MCU
    MCU -->|PC13| LED["User LED (D1)"]
    MCU <--> HDR["Pin headers J3 / J4<br/>27 GPIO + power"]
```

---

## Schematic sections

**1. USB-C input (J1)**
- VBUS goes to the +5V net, with C1 (10 µF) as bulk capacitance.
- CC1/CC2 each have a 5.1 kΩ pull-down (R1, R2). This tells a USB-C power source that the board is a "sink", so it turns on 5 V.
- D+ and D- are duplicated on both sides of the connector, so the cable works either way up. I joined each pair at the connector and routed it to PA12 and PA11.

**2. 3.3 V regulator (U1)**
- AP2112K-3.3 LDO. The EN pin is tied to VIN so the regulator is always on.
- C2 (10 µF) is the output capacitor.

**3. MCU power and decoupling (U2)**
- Each VDD pin has its own 100 nF capacitor (C5, C6, C7, C10), placed as close to the pin as possible.
- VDDA has C8 (100 nF) and C9 (1 µF).
- VCAP1 has the 4.7 µF capacitor that the internal core regulator needs (C3).
- The exposed pad underneath the QFN is GND and has 5 thermal vias.

**4. Clock (Y1)**
- A 25 MHz crystal with 15 pF load caps (C11, C12). The firmware has to be told the HSE is 25 MHz.

**5. Reset and boot**
- RESET: SW1 pulls NRST to GND, and C4 (100 nF) filters noise on NRST.
- BOOT0 is pulled low by R3 (10 kΩ), so the chip normally runs your program. SW2 pulls it to 3.3 V to enter the built-in USB DFU bootloader.
- BOOT1 (PB2) is held low with R4 (10 kΩ).

**6. User LED**
- D1 and R5 (1 kΩ) are connected from +3V3 to PC13, so the LED turns **on when PC13 is driven low**.

**7. Debug**
- J2 is the SWD header: 3V3, SWDIO (PA13), SWCLK (PA14), GND. It connects directly to an ST-LINK.

---

## Pinout

**J3 (left header)**

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | +5V | 11 | PB9 |
| 2 | GND | 12 | NC |
| 3 | +3V3 | 13 | NC |
| 4 | PA15 | 14 | NRST |
| 5 | PB3 | 15 | PA0 |
| 6 | PB4 | 16 | PA1 |
| 7 | PB5 | 17 | PA2 |
| 8 | PB6 | 18 | PA3 |
| 9 | PB7 | 19 | PA4 |
| 10 | PB8 | 20 | GND |

**J4 (right header)**

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | +3V3 | 9 | PB12 |
| 2 | GND | 10 | PB10 |
| 3 | PA10 | 11 | PB1 |
| 4 | PA9 | 12 | PB0 |
| 5 | PA8 | 13 | PA7 |
| 6 | PB15 | 14 | PA6 |
| 7 | PB14 | 15 | PA5 |
| 8 | PB13 | | |

**J2 (SWD):** 1 = +3V3, 2 = SWDIO, 3 = SWCLK, 4 = GND

Useful peripheral pins:
- USART1: PA9/PA10
- USART2: PA2/PA3
- I2C1: PB6/PB7 or PB8/PB9
- SPI1: PA5/PA6/PA7
- SPI2: PB13/PB14/PB15
- ADC: PA0–PA7, PB0, PB1

---

## Layout and design decisions

These are the choices I made, and why:

1. **Header pins follow the MCU's pin order.** I reordered J3 and J4 so the signals leave the chip in the same order they reach the headers. That way none of the 27 GPIO traces cross each other, and most routing fits on the top layer.
2. **PC14/PC15 are left unconnected.** On the F411 these are weak, slow pins (about 3 mA), meant for a 32.768 kHz RTC crystal. The HSE crystal sits right next to them, so there was no clean way to bring them out. I kept them free for a future low-speed (LSE) crystal.
3. **Crystal routing.** XIN goes straight to the pad. XOUT is threaded between the crystal's own pad rows, which is why the board uses 0.15 mm clearance. The load capacitors sit right beside the crystal to keep the loop small.
4. **Each decoupling cap has its own GND via.** Every capacitor's ground pad drops straight into the ground pour through a via next to it, so the current return path stays short. The trade-off was VDDA: C8/C9 sit a little farther from their pin to leave room for the GPIO fan-out.
5. **USB D+/D- routed as a pair.** The duplicate D+/D- pads are joined at the connector with one via each. Both lines take the same short path to PA11/PA12, and D- goes around the D+ and SWDIO vias near the MCU.
6. **The LED was moved next to PC13.** Its original spot near the USB connector was cut off by the USB lines, so I placed D1/R5 beside PC13 instead.
7. **The SWD header is rotated 180°** so the SWDIO/SWCLK traces on the bottom layer don't cross. The reset button was flipped so NRST arrives from the left.
8. **Thermal vias and ground pours.** There are 5 vias in the QFN exposed pad, and both layers have a GND pour. When the top pour went missing, the crystal, regulator and some capacitor grounds became isolated "islands". Re-adding it fixed this, and taught me why a continuous ground matters.
9. **Power tracks are wider:** +5V uses 0.5 mm tracks, and signals use 0.2 mm.

---

## Bill of materials

| Ref | Value | Footprint | Qty |
|---|---|---|---|
| U2 | STM32F411CEU6 | QFN-48 7×7 mm, EP 5.6 mm | 1 |
| U1 | AP2112K-3.3 | SOT-23-5 | 1 |
| Y1 | 25 MHz crystal | 3225 4-pin | 1 |
| J1 | USB-C receptacle (USB 2.0, 16P) | HRO TYPE-C-31-M-12 | 1 |
| J2 | 1×4 pin header (SWD) | 2.54 mm | 1 |
| J3 | 1×20 pin header | 2.54 mm | 1 |
| J4 | 1×15 pin header | 2.54 mm | 1 |
| SW1, SW2 | Tactile switch (RESET, BOOT0) | Omron B3U-1000P | 2 |
| D1 | LED | 0603 | 1 |
| C1, C2 | 10 µF | 0603 | 2 |
| C3 | 4.7 µF | 0603 | 1 |
| C4, C5, C6, C7, C8, C10 | 100 nF | 0603 | 6 |
| C9 | 1 µF | 0603 | 1 |
| C11, C12 | 15 pF | 0603 | 2 |
| R1, R2 | 5.1 kΩ | 0603 | 2 |
| R3, R4 | 10 kΩ | 0603 | 2 |
| R5 | 1 kΩ | 0603 | 1 |

**Total: 27 parts**

---

## Design verification

- **ERC:** passes. Unused pins are marked with no-connect flags, and power flags are set.
- **DRC:** 0 errors and 0 unconnected items. Six silkscreen warnings remain, where reference labels overlap pads or the board edge. They are cosmetic only.
- **Routing:** about 400 track segments and 50 vias.

> **Note:** always open the board through `stm32_black_pill.kicad_pro`. Opening the `.kicad_pcb` file by itself loads default 0.2 mm rules, and DRC then reports false clearance errors.

---

## How to program it

**Option 1: USB DFU (no extra hardware)**
1. Connect USB-C.
2. Hold **BOOT0**, press and release **RESET**, then release BOOT0.
3. Flash with **STM32CubeProgrammer** (USB mode) or the **Arduino IDE** with the STM32duino core (upload method: DFU).

**Option 2: SWD**
Connect an ST-LINK to J2 (3V3, SWDIO, SWCLK, GND). Then use STM32CubeIDE, or OpenOCD + GDB, to flash and debug.

**First test:** blink PC13. Remember the LED is active-low, so writing 0 turns it on.

---

## Repository structure

```
stm32_black_pill.kicad_pro   ← open this first
stm32_black_pill.kicad_sch   schematic
stm32_black_pill.kicad_pcb   layout
images/                      renders and screenshots
README.md
```

---

## What I learned

- Reading a datasheet to work out the power, clock, reset and boot circuits an MCU needs.
- Why decoupling capacitors must sit next to each pin, with a short path to ground.
- USB-C basics: CC pull-downs, reversible D+/D- pairs.
- Placing parts so the routing becomes easy, and planning the pin order around the chip.
- Using netclasses, clearances, vias, ground pours, thermal relief and thermal vias.
- Reading ERC/DRC reports and fixing real violations, such as clearance errors, dangling tracks and isolated ground islands.

## Next steps

- [ ] Fix the remaining silkscreen labels
- [ ] Export Gerbers and get a manufacturing quote
- [ ] Add an LSE crystal (PC14/PC15) in a v2
- [ ] Write bare-metal firmware for the board (GPIO, UART, USB)

---

*Designed by Adewale Adepelumi, University of Lagos, 2026. Feel free to use and adapt this design.*
