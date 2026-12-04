AXI Interconnect — Design & Verification

Project Overview

Designed and verified a 4×4 AXI Interconnect using SystemVerilog and UVM, connecting four master interfaces to four slave interfaces.

Key Features Verified

- Verified all five AXI channels: Write address(AW), write data(W), write response (B), Read address(AR), and Read data (R).
- Tested address decoding(, transaction routing, and arbitration(selecting one master when multiple masters request access to the same slave at the same time).
- Verified FIXED(same address), INCR(addr increments), and WRAP(wrap back if it reaches boundary) burst transactions.
- Checked VALID–READY handshakes and backpressure scenarios.(sender valid ,receiver is ready then handshake and backpressure means till thereceiver ready it will stop the sender to pass the information).
- Verified response handling, including OKAY(success), SLVERR(slave error), and DECERR(there is no slave at that address).
- Tested simultaneous requests from multiple masters and arbitration behavior.

Verification Methodology

- Developed a UVM-based testbench using sequencer, driver, monitor, and scoreboard components.
- Applied directed(specific i/ps to test particular scenarios) and constrained-random stimulus(predefined constraints to test diff scenarios).
- Used assertions to check protocol behavior and transaction correctness.
- Implemented functional coverage to track verification scenarios.
- Checked expected output versus actual transactions  using the scoreboard.

Tools Used

- Systemverilog
- UVM
- Synopsys VCS
- Questa
- Linux

Test Results

- Number of test cases: [3]
- Tests passed: [3]
- Tests failed: [0]
- Functional coverage: [70]%

How to Run

1. Open the simulation directory.
2. Compile the RTL and UVM testbench using the provided Makefile.
3. Run the required test using the supported VCS or Questa.
4. Generate the coverage report using URG.
5. Review the simulation logs and coverage report.
