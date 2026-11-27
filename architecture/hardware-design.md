
# SmartDesk - Hardware Architecture

## 1. Overview

The SmartDesk hardware system consists of a custom
L-shaped desktop, motorized standing desk frame,
embedded controller, and expandable smart accessories.

## 2. Mechanical Specifications

| Specification | Value |
|---------------|-------|
| Main desktop length | 68 inches |
| Right desktop length | 55 inches |
| Desktop depth | 28 inches |
| Preferred thickness | 1.5 inches |
| Corner joint | 45-degree miter |
| Material | Solid wood or butcher block |
| Finish | Dark walnut |
| Frame | Electric L-shaped standing desk |

## 3. Hardware Components

### Primary Components

- Wooden desktop
- Motorized standing desk frame
- Factory motor controller
- Factory control keypad
- ESP32-S3 microcontroller
- Regulated power supply
- Compatible communication interface

### Future Components

- RGB LED lighting
- Temperature sensors
- Humidity sensors
- Presence sensors
- Ambient light sensors
- Computer power interface
- Additional ESP32 controllers

## 4. Hardware Architecture

The ESP32 will communicate with the existing factory
motor controller through a verified compatible interface.

The factory motor controller will remain responsible
for motor operation, synchronization, travel limits,
and anti-collision protection.

The ESP32 will not directly power the desk motors.

## 5. Power Management

- Retain the factory motor power supply.
- Provide regulated power to the ESP32.
- Verify voltage and current requirements.
- Protect sensitive electronic components.
- Maintain organized cable management.
- Separate mains power from low-voltage electronics.

## 6. Hardware Safety

- Preserve factory safety mechanisms.
- Maintain manual keypad functionality.
- Prevent unintended desk movement.
- Require local confirmation for movement.
- Stop movement on communication failure.
- Prevent automatic movement after power restoration.
- Verify structural stability and load capacity.
- Protect wiring from moving components.

## 7. Hardware Testing Strategy

1. Inspect mechanical components.
2. Assemble and test the standing desk.
3. Verify factory safety features.
4. Test ESP32 functionality independently.
5. Test wireless communication using an LED.
6. Verify motor controller interface compatibility.
7. Test controlled desk movement.
8. Validate failure and emergency stop behavior.

## 8. Expandability

Additional hardware modules should be independently
replaceable and configurable.

Future devices should communicate through standardized
interfaces without requiring changes to the core
desk controller.

## 9. Hardware Status

Status: Planning

Pending decisions:

- Desktop material and supplier
- Motorized frame manufacturer
- Motor controller model
- Communication protocol
- Power supply specifications
- Electronics enclosure
- Final component selection
