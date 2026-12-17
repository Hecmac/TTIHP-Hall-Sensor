<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project implements a mixed-signal Hall effect sensor on the Tiny Tapeout IHP26a shuttle using the IHP SG13G2 130 nm process.

## Physical implementation

The upper section of the layout contains the placed-and-routed digital logic. The custom Hall plate, analog signal-conditioning chain and comparator bank occupy the lower section.

![Annotated Hall sensor layout](hall-sensor-layout-annotated.png)

A 40 µm × 40 µm cross-shaped Hall plate generates a small differential voltage in response to a magnetic field. The plate terminals are rotated at approximately 100 kHz to reduce constant sensor offsets.

The signal passes through a spike-removal RC filter, differential amplifiers and three OTA-C low-pass filter stages. The conditioned output is a DC level proportional to the magnetic-field strength.

![Hall sensor analog signal chain](hall-sensor-analog-chain.png)

A resistor ladder and eight Schmitt comparators form a simple Flash ADC. These comparator outputs enter the digital core as an eight-level field-strength indication.

After power-up, the digital logic performs a short startup calibration and selects the next inactive comparator as the trigger threshold. The comparator states are displayed as eight red or green squares over VGA. Crossing the calibrated threshold also enables the animated greeting.

![Hall sensor digital logic](hall-sensor-digital-logic.png)

The digital core generates a 640 × 480 VGA signal using a 25.175 MHz pixel clock. The display contains a moving checkerboard background, the eight Hall sensor status indicators and an animated text message.

## Current status

The design is complete, simulation verified and passes Magic DRC.

It was not submitted to the IHP26a shuttle because the final physical-verification process took longer than anticipated, causing the submission deadline to be missed. The design has therefore not yet been fabricated or tested in silicon.

## How to test

1. Connect a VGA PMOD and a compatible 640 × 480 display.
2. Power and reset the design, then allow approximately 100 ms for startup calibration.
3. Bring a strong magnet close to the chip.
4. The red and green status squares should change as comparator thresholds are crossed.
5. Crossing the calibrated trigger level enables the animated greeting.

## External hardware

- Tiny Tapeout demo board
- Strong magnet
- VGA PMOD
- VGA-compatible display

## Check hecmac.au/chip/ for the full writeup.