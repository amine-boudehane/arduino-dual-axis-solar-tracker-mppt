# Dual-Axis Solar Tracker with MPPT Control (Arduino Mega 2560)

## Overview
Master's thesis project (Electronics, option Automation and Systems, University of Batna 2, June 2018). Study and realization of an automatic dual-axis solar tracking system with MPPT control for a solar panel, based on the Arduino Mega 2560.

**Original title (French):** Étude et réalisation d'un système suiveur automatique avec commande MPPT d'un panneau solaire basé sur l'Arduino Mega 2560

## How it works
- Four LDR sensors (left, right, up, down), each with a 10 kΩ resistor, are read by the analog inputs A0 to A3 of the Arduino Mega 2560 to find the position of the sun.
- Two stepper motors, driven by L298N motor drivers, move the panel along two axes (east-west and north-south).
- A boost converter between the solar panel and the load is controlled with an MPPT algorithm (Perturb and Observe, P&O) to get the maximum power from the panel.
- Batteries store the energy produced by the panel.

## Hardware
- Microcontroller: Arduino Mega 2560 (ATmega2560)
- Solar panel
- 4 LDR sensors with 10 kΩ resistors
- 2 stepper motors with L298N drivers
- LCD display
- Boost converter (inductor, MOSFET switch, diodes, capacitor, TIL111 optocoupler)
- Batteries

## Mechanics
The panel is moved by a small and a large pinion connected by a belt.

## Simulation
The control circuit (Arduino Mega 2560 and LCD display) was simulated in Proteus ISIS.

## Author
Amine Boudehane
