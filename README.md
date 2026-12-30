# 12V Battery Level Indicator

## Overview
A simple electronic circuit that indicates the charge level of a 12V battery using LEDs, so the battery condition can be checked at a glance without a multimeter.

## Tools / Components
- 12V battery
- Resistors forming a voltage-sensing / divider network
- Comparator or transistor switching stage
- LEDs for level indication
- Breadboard / PCB, connecting wires, and a multimeter for calibration

## What I Did
- Studied how battery terminal voltage changes with charge level
- Built the sensing and LED indication circuit
- Tested the indicator at different battery voltages and compared readings with a multimeter
- Documented the project as part of my EEE coursework at Daffodil International University

## Concepts Used
Voltage division, threshold detection, LED interfacing, and basic analog electronics.

## Calibration Guidance

- Compare each LED threshold against a multimeter reading at the battery terminals, ideally with the battery rested and no heavy load connected.
- Note that terminal voltage sags under load and rises during charging, so the same battery can show different levels in those states.
- Check polarity before connecting; a series fuse or current-limited supply protects the sensing network during testing.
- Record the measured voltage for every LED transition so the divider values can be adjusted repeatably.
