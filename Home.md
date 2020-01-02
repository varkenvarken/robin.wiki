Welcome to the robin wiki!

Basically this is a rolling list of plans for the SoC that I am implementing on an iCEbreaker board.

* optimizations in the cpu: less complex state machine and tighter read cycle
* nitpick source files with iverilog [because yosys is very lenient]
* implement a small fixed point math library to get a feel for code density and speed
* memory mapped access to leds,buttons and perhaps gpio
* Reset button, with proper debouncing [done [Blog article](https://fpga.michelanders.nl/2020/01/monitor-program-reset-button.html)]
* halt and reset vectors on the cpu
* assembler for the new cpu [mostly done, but undocumented]
* better/bigger memory system [currently limited to 8K block ram. want to extend to spram, another 6K rom and perhaps spi flash with a rudimentary file system]
* Memory mapped serial I/O [done mostly, but undocumented]
* CPU, with ALU [done mostly, but undocumented]
* UART, with FIFOs [done]
* UART, basic echoing [done [Blog article](https://fpga.michelanders.nl/2019/12/adding-uart.html)]
