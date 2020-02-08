The [Simulator](https://github.com/varkenvarken/robin/blob/master/simulator.py) allows you to run an executable file (*.bin) in software emulation instead of on the iCEbreaker.

Its behavior should be bit for bit compatible with the actual [cpu implementation](https://github.com/varkenvarken/robin/blob/master/cpu.v).

This allows for easier debugging because with the simulator we can perform single stepping and set breakpoints but once we verify that the simulator behaves just like the actual hardware we can automate regression test for the compiler and assembler and have them run as part of a commit action on GitHub. 

This will not guarantee that the hardware is functioning properly but will at least verify whether changes in the compiler or assembler would break something.
