# AUTOSAR-style LED Controller

A Tiva C TM4C123GH6PM embedded C exercise demonstrating a layered software design and simple cyclic scheduler.

- `final_project/main.c` starts the OS.
- `Os.c` uses SysTick callbacks and a 20 ms base tick to schedule application tasks.
- `App.c` initializes modules, checks the button every 20 ms, refreshes the LED every 40 ms and toggles the LED on a button press in the application task (60 ms).
- `Port`, `Dio`, `Gpt`, `Mcu`, `Det`, `Button` and `Led` modules provide configuration, driver and application services.

## Build context

Use a CCS project for TM4C123GH6PM, preserving the included startup file, linker command file and [target configuration](final_project/targetConfigs/). The [original generated makefile](final_project/Debug/makefile) references CCS 12.7 and TI ARM compiler 20.2.7.LTS. Regenerate the build configuration for your installation rather than relying on its absolute paths. Existing source author notices remain intact.

This demonstrates AUTOSAR-style layering; it is not claimed to be a complete or certified AUTOSAR stack.
