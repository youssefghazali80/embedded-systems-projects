# Ultrasonic Distance Measuring System

An ATmega32 exercise implementing ultrasonic distance measurement and LCD display.

The main loop in [project4_2/main.c](project4_2/main.c) initializes the LCD and ultrasonic driver, reads distance repeatedly and updates the display. The source also contains GPIO, input-capture (ICU) and LCD drivers.

The original AVR build specifies ATmega32 and an 8 MHz CPU clock. Consult [project4_2/Debug/makefile](project4_2/Debug/makefile) and the associated source configuration. The [Proteus simulation](project4_2%20proteus/project4.pdsprj) is provided; verify its firmware reference and MCU clock when opening it.

The original firmware image, build recipes and circuit files are retained. Hardware operation and measurement accuracy have not been independently validated.
