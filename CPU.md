The CPU is currently a simple, non-pipelined risc design.

It features 16 32-bit registers and a single ALU, although address calculations and branch target calculations are done by separate adders. Registers and opcodes are [documented in this spreadsheet](https://docs.google.com/spreadsheets/d/1m5of9HBIpvjJgq9cXERxHCaBias4ReL4gHMI1H4NIDQ/edit?usp=drivesdk).

A distinctive feature is that alu operations are not implemented as separate instructions. Instead, there is a single 'alu' instruction that performs the operation stored in the lower byte of the flags register (R13). This makes it possible to keep (almost) all instructions 16-bit.

Because there are no dedicated call and return instructions these activities are typically performed using two or more instructions involving JAL (jump and link, i.e. jump to and address while simultaneously saving the program counter in a register). This is easy enough to deal with by defining suitable macros in the assembler but does not produce very compact code.

While working on a simple C-compiler it became quickly clear that the original decision not to included dedicated push/pop instructions made for very bloated code as each push/pop action involved two instruction, one to update the stack pointer and one to actually read or write the other register. So I added them along with seteq and setne instructions.

Future research will be focused on analyzing more coding needs as well as optimizing the complexity and performance of the cpu.