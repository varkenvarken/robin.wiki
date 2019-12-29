The CPU is currently a simple, non-pipelined risc design.

It features 16 32-bit registers and a single ALU, although address calculations and branch target calculations are done by separate adders. Registers and opcodes are [documented in this spreadsheet](https://docs.google.com/spreadsheets/d/1m5of9HBIpvjJgq9cXERxHCaBias4ReL4gHMI1H4NIDQ/edit?usp=drivesdk).

A distinctive feature is that alu operations are not implemented as separate instructions. Instead, there is a single 'alu' instruction that performs the operation stored in the lower byte of the flags register (R13). This makes it possible to keep (almost) all instructions 16-bit.

Because there are no dedicated push, pop, call and return instructions these activities are typically performed using two or more instructions. This is easy enough to deal with by defining suitable macros in the assembler but does not produce very compact code. Future research will be focused on analyzing coding needs and perhaps implementing some key instructions as well as optimizing the complexity and performance of the cpu.