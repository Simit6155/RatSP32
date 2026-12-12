# RatSP32

RatSP32 is a custom ESP32-based remote controller designed to control a PC and other devices over Wi-Fi.

The project combines custom hardware and firmware into a standalone wireless controller. The ESP32 handles the buttons, OLED display, LEDs, buzzer, Wi-Fi connection, and command communication with a PC.

A Python listener is included for the receiving side. Commands sent by the RatSP32 are received by the listener and mapped to actions on the computer.

![IRL photo of the RATSP32](./foto1.jpeg)

## Features

- ESP32-based wireless controller
- Wi-Fi communication with a PC
- Bluetooth-capable hardware
- Custom firmware
- 128x64 OLED display
- 4 physical buttons
- 4 status LEDs
- Buzzer for feedback
- Python PC listener
- Token-based command authentication
- Customizable commands and actions
- Custom-designed PCB

## Hardware

The RatSP32 was designed as a standalone controller rather than a breadboard-based prototype.

The PCB integrates:

- ESP32
- OLED display
- 4 buttons
- 4 LEDs
- Buzzer
- Supporting components and connections

I designed the PCB and created the Gerber files used to manufacture it.

## Software

The ESP32 firmware connects to the configured Wi-Fi network and communicates directly with the Python listener over TCP.

The controller sends commands in the following format:

`TOKEN|COMMAND`

The Python listener receives these commands and executes the corresponding action on the PC.

Because the command system is programmable, the controller can be adapted for different applications without changing the hardware.

## Python Listener

The included Python listener acts as the PC-side receiver for RatSP32.

It provides the interface between the physical controller and the computer, allowing commands from the ESP32 to trigger PC actions.

The command mapping can be modified to add or replace functionality.

## PCB

The PCB was designed specifically for RatSP32, including the ESP32 and all of the controller's peripherals on a single board.

The Gerber files are included in the repository for manufacturing.

## Future Plans

- Bluetooth control for my NiboBurger robot
- Improved PCB revision
- Better charging and battery-management circuit
- More configurable commands
- Support for additional devices
