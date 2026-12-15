# Dual-Microcontroller Door Locker

An educational ATmega32 exercise demonstrating a two-controller architecture, password interaction and actuator control.

## Proteus circuit schematic

![Dual-microcontroller door locker — original Proteus schematic](media/proteus-schematic.png)

Original Proteus circuit screenshot showing the two ATmega32 controllers, keypad and LCD user interface, external EEPROM with pull-up resistors, motor driver and buzzer. The controllers implement the password interaction and actuator-control roles described below. This is a simulation schematic, not evidence of physical hardware validation.

| Controller | Source | Role |
| --- | --- | --- |
| User interface (MC1) | [final_project_m1/](final_project_m1/) | Keypad, LCD, password interaction, UART and timer events |
| Control unit (MC2) | [final_project_m2/](final_project_m2/) | UART, external EEPROM/TWI, motor/PWM, buzzer and timer events |

Both original build recipes specify ATmega32 and an 8 MHz clock. Build and configure each controller separately, preserving their source-specific configuration. The [Proteus project](final_project.pdsprj) represents the complete exercise; verify the firmware references match the correct MCU.

The password-handling example is a classroom project and has not been evaluated as a real access-control or safety system.
