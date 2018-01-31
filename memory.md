# DDR SDRAM (Double data rate SDRAM)
| functionality | comment
| ------------- | -------
| clock speed |
| CAS (Column Access Strobe) | See CL.
| CL (Column access strobe Latency) | Number of clock cycles it takes for the RAM to deliver a piece of data requested by the CPU. A high CL [latency] blocks fast clock speeds. The lower the rating, the better.
| memory bandwidth, maximum |
| memory channels, maximum | [How many memory channels does the CPU support?](cpu) [How many memory channels does the Motherboard support?](motherboard)
| memory size, maximum |
| V (Voltage)

# DRAM (Dynamic RAM)
## DIMM (Dual In-line Memory Module)
* What DIMM sizes does the motherboard support, for example, 4GB, 8GB, 16GB?

| pins | comment
| ---- | -------
| 288  | DDR4
| 260  | DDR4 SO-DIMM
| 240  | DDR3
| 204  | DDR3 SO-DIMM

A motherboard DRAM either implements RDIMM or UDIMM.

| DIMM type | description | purpose
| --------- | ----------- | -------
| RDIMM (Registered DIMM) | Registered or buffered memory implemented in DIMM. Each read or write is buffered for one cycle between the memory bus and the DRAM; causing a performance penalty (1 extra cpu cycle per r/w). | When scalability and robustness outweighs the need for a low price; registered RAM allows more RAM at the cost of some speed, and possibly expense.
| UDIMM (unregistered DIMM) | Unregistered or unbuffered memory implemented in DIMM | Systems with "smallar" amount of memory that will not expand.

## memory rank
* Wikipedia [Memory rank](https://en.wikipedia.org/wiki/Memory_rank)
* serverfault [DIMMs: Single vs. Double vs. Quad Rank](https://serverfault.com/questions/69612/dimms-single-vs-double-vs-quad-rank)

A memory rank is two or more independently sets of DRAM chips connected to the same address and data buses (64bit, 72bit EEC). A memory module can have ranks: single, double, quad, octal.
* "Increasing the number of ranks per DIMM is mainly intended to increase the memory density per channel. Too many ranks in the channel can cause excessive loading and decrease the speed of the channel." (Wikipedia)
* How many ranks does the [motherboard](motherboard) memory controller support?
* The practical consequence is the density of RAM on a memory module. If a single rank RAM is 8GB, a double rank would be 16GB, quad 32GB, and so on.

# GDDR (Graphics DDR) SDRAM

# RAM (Random-Access Memory)
| feature | description | comment
| ------- | ----------- | -------
| ECC (Error Correcting Code) | Requires support by **(1)** [RAM](#ram) and on **(2)** [CPU](cpu) and **(3)** [motherboard](motherboard).
| Intel `XMP` (Extreme Memory Profile) | Allows automatic adjustment of overclocking RAM. |

# SDRAM (Synchronous DRAM)
