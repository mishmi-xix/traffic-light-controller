# Traffic Light Controller (Verilog, Vivado)
Modified by Adrija Roy. Based on the T-intersection controller project by Arjun Narula.

## Changes
- Renamed project, files and modules
- Added the missing side-road yellow in state S6
- Corrected state durations to 7, 2, 5, 2, 3, 2 clock cycles
- Blocking assignments and `always @(*)` for output logic; `localparam` constants
- Fixed a 32-bit overflow that cut the testbench short
