# 8-LED Binary Counter

## Overview

This is a simple 8-bit binary counter using a NE555 timer IC and a CD4020 binary counter. <br>
Eight LEDs display the binary count, going up based on the NE555 astable timer timing, which can be controlled from a potentiometer.

I made this for Week 3 of [Hack Club](https://hackclub.com/)'s [Resolution Program](https://resolution.hackclub.com/)'s Hardware Pathway.

![3D PCB Image](attachments/Binary-Counter-PCB-3D.png)

## How it works

An NE555 timer, configured in astable mode, generates a square-wave clock signal with a 100k potentiometer that determines its speed.<br>
A CD4020 binary counter recieves the clock signal and increments the counter which is outputted in binary via 8 LEDs.

## Schematic

![Schematic Image](attachments/Binary-Counter-Schematic.png)

## PCB

![PCB Image](attachments/Binary-Counter-PCB.png)

## KiCanvas

See it [here](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2FConstintCreations%2FBinary-Counter%2Fblob%2Fmain%2Fsrc%2Fkicad%2FRH3-ICs.kicad_pro)!
