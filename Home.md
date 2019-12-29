Welcome to the robin wiki!

Basically this is a rolling list of plans for the SoC that I am implementing on an iCEbreaker board.

* nitpick source files with iverilog [because yosys is very lenient]
* Reset button, with proper debouncing [planned]
* halt and reset vectors on the cpu
* assembler for the new cpu
* better/bigger memory system [currently limited to 8K block ram. want to extend to spram and another 4K rom]
* Memory mapped serial I/O [done mostly, but undocumented]
* CPU, with ALU [done mostly, but undocumented]
* UART, with FIFOs [done]
* UART, basic echoing [done [Blog article](https://fpga.michelanders.nl/2019/12/adding-uart.html)]
