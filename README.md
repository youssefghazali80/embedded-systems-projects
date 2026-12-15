# Embedded Systems Projects

A collection of embedded C and desktop C exercises covering AVR microcontrollers, ARM Cortex-M4, peripheral drivers, interrupt-driven applications and layered automotive-style software.

## Projects

| Project | Platform | Concepts |
| --- | --- | --- |
| [AUTOSAR-style LED controller](Autosar_Project/) | TI TM4C123GH6PM (Tiva C) | Layered drivers, DIO, port configuration, SysTick scheduling, button and LED tasks |
| [Vehicle temperature and engine simulation](car%20engine%20and%20room%20temperature%20control/) | Desktop C | Menus, state handling, conditional compilation, vehicle speed and temperature logic |
| [Distance measuring system](distance_measuring_system/) | ATmega32 | Ultrasonic ranging, input capture, GPIO and LCD |
| [Door locker system](door%20locker%20security%20system/) | Two ATmega32 controllers | UART, keypad, LCD, external EEPROM, timers, motor and buzzer |
| [Temperature-controlled fan](fan_controller_with_temperature/) | ATmega32 | LM35 sensor, ADC, PWM, motor control and LCD |
| [Stopwatch](stop_watch/) | ATmega32 | Timer interrupts, external interrupts and multiplexed seven-segment displays |

Each project directory contains its own README describing its source and hardware/build context.

Original Proteus circuit screenshots are available in the project documentation: [temperature-controlled fan](fan_controller_with_temperature/#proteus-circuit-schematic), [ultrasonic distance measuring system](distance_measuring_system/#proteus-circuit-schematic), and [dual-microcontroller door locker](door%20locker%20security%20system/#proteus-circuit-schematic).

## Toolchains

- AVR firmware: AVR-GCC, AVR libc and AVR binutils. The existing generated build recipes specify ATmega32. The configured clock differs per project; consult each README and original makefile.
- TI firmware: Code Composer Studio (CCS), with the TI ARM compiler. The original recipes reference CCS 12.7 and ARM compiler 20.2.7.LTS for TM4C123GH6PM.
- Desktop C: a standard C compiler, such as GCC.
- Proteus projects: compatible Proteus software, where a simulation project is included.

## Build and simulation notes

The original source directories, generated makefiles, linker/startup code, target configurations and available prebuilt firmware are retained. The committed build recipes were generated on another machine and may require regeneration or adjustment for local compiler and project paths. No CCS/Eclipse project metadata is committed, so importing a complete ready-to-build IDE project is not guaranteed.

For AVR projects, inspect the original `Debug/makefile` and `Debug/subdir.mk`, configure the appropriate MCU and clock and regenerate the project build in your toolchain as necessary. For simulation, open the relevant `.pdsprj` in Proteus and verify that the firmware paths point to the matching controller image.

Intermediate compiled objects, dependency files, map files, disassembly listings and link metadata are reproducible build products and are excluded from the repository. Existing flashable binaries and simulation files are retained because a fully reproducible cross-toolchain build has not yet been verified.

## Validation and attribution

This is an educational collection, not production automotive firmware or a certified security system. Review individual driver configurations and exercise limitations before hardware use. Existing authorship and third-party notices in source files are preserved. No new license is asserted for the collection.
