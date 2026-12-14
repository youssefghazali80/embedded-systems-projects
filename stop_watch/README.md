# AVR Stopwatch

An ATmega32 stopwatch exercise using interrupt-driven timing and multiplexed seven-segment displays. The [application](project/main.c) configures Timer1 compare-match interrupts for periodic time updates and external interrupts for user controls.

The original build specifies ATmega32 and a 1 MHz CPU clock. Review [project/Debug/makefile](project/Debug/makefile) and the source-specific timer configuration. The [Proteus simulation](proteus_file%20_for%20the%20project.pdsprj) is included.

This project retains its original source, build recipe and available firmware. Some legacy AVR headers and compiler flags may require adjustments for newer toolchains; hardware timing has not been independently validated.
