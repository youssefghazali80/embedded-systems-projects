# Ultrasonic Distance Measuring System

An ATmega32 exercise implementing ultrasonic distance measurement and LCD display.

## Proteus circuit schematic

![Ultrasonic distance measuring system — original Proteus schematic](media/proteus-schematic.png)

Original Proteus circuit screenshot showing an ATmega32, HC-SR04 ultrasonic sensor and character LCD. The firmware uses the trigger/echo interface and timer input capture to calculate distance and display the result. This is a simulation schematic, not evidence of physical hardware validation.

The main loop in [project4_2/main.c](project4_2/main.c) initializes the LCD and ultrasonic driver, reads distance repeatedly and updates the display. The source also contains GPIO, input-capture (ICU) and LCD drivers.

The original AVR build specifies ATmega32 and an 8 MHz CPU clock. Consult [project4_2/Debug/makefile](project4_2/Debug/makefile) and the associated source configuration. The [Proteus simulation](project4_2%20proteus/project4.pdsprj) is provided; verify its firmware reference and MCU clock when opening it.

The original firmware image, build recipes and circuit files are retained. Hardware operation and measurement accuracy have not been independently validated.
