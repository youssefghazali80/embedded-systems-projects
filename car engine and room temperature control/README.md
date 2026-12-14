# Vehicle Engine and Temperature Control Simulation

A desktop C command-line simulation of basic vehicle state handling. The menu controls engine on/off state, traffic-light-based speed selection, room temperature and, when enabled by the compile-time macro, engine temperature control.

## Build and run

From this directory with GCC installed:

~~~bash
gcc -std=c99 -Wall -Wextra c_project/main.c -o vehicle_sim
./vehicle_sim
~~~

On Windows, run the produced executable using the appropriate shell. Select a menu option to start the simulation, edit the sensor values or exit.

The implementation is in [c_project/main.c](c_project/main.c). The [avr_1/](avr_1/) directory contains an original AVR project scaffold, but its `avr.c` is empty; it is not a functional AVR port of the simulation.

This is educational desktop software, not vehicle control firmware.
