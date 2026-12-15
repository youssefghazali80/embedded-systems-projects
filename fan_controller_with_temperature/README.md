# Temperature-Controlled Fan

An ATmega32 embedded C exercise for temperature monitoring and speed control. The application reads an LM35 temperature sensor through the ADC, selects a fan state and PWM level based on the configured temperature bands, and displays the readings on an LCD.

## Proteus circuit schematic

![Temperature-controlled fan — original Proteus schematic](media/proteus-schematic.png)

Original Proteus circuit screenshot showing the ATmega32, LM35 temperature sensor, LCD, L293D motor driver, DC motor, and virtual oscilloscope used to observe the PWM signal. This is a simulation schematic, not evidence of physical hardware validation.

See [codes/main.c](codes/main.c) for application logic and the module files in [codes/](codes/) for ADC, LM35, PWM, motor, GPIO and LCD drivers. The original AVR build specifies ATmega32 and a 1 MHz CPU clock. Inspect [codes/Debug/makefile](codes/Debug/makefile) and the associated `subdir.mk`.

The [Proteus simulation](project3.pdsprj) is included. Confirm the MCU clock and firmware path for your build. This is a demonstration, not a validated thermal controller.
