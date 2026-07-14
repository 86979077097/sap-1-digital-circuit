# sap-1-digital-circuit
An 8-bit SAP-1 computer architecture schematic built at the logic gate level using the "Digital" software.

This project represents the hardware design and logic schematic of an 8-bit **SAP-1 (Simple As Possible)** computer, built and visualized using the open-source software [Digital](https://github.com/hneemann/Digital). 

This is not a software simulator written in code, but a virtual hardware representation at the logic component level (logic gates, registers, multiplexers, tri-state buffers). The project illustrates how data physically flows across a common bus, demonstrating the classic *fetch-decode-execute* cycle.

## Hardware Architecture

The system is built around an 8-bit common bus (W-Bus) and integrates the following essential modules:

* **Program Counter (PC):** Manages the address of the next instruction to execute (4 bits).
* **Memory Address Register (MAR):** Processes and stores the current memory address (4 bits).
* **RAM (16x8):** Combined memory space for instructions and data (simulated here using a ROM component).
* **Instruction Register (IR):** Holds the instruction currently being decoded and separates the opcode from the operand.
* **Microcode Controller:** The "brain" of the system. It generates the 16-bit control word (with the 4 Most Significant Bits grounded and unused) necessary to activate drivers (Enable) and registers (Load) at each clock cycle.
* **ALU & Registers:** An Arithmetic Logic Unit (the attached `sumator_scazator_8b.dig` module) that executes operations using data from the **Accumulator (A)** and **B Register**.
* **Output Register:** A register connected directly to an 8-LED interface to visualize the binary result of the processed operations.

## Execution Cycle

The processor's logic is strictly divided into two machine cycles for every instruction, with each cycle consisting of exactly **3 T-states (clock cycles)**:
* **Fetch Cycle (T1 - T3):** The processor outputs the PC to the MAR, reads the memory, and loads the instruction into the IR.
* **Execute Cycle (T4 - T6):** The Microcode Controller decodes the opcode and triggers the specific control signals to execute the operation. 

## Test Program (Hardcoded in RAM)

The RAM component contains a small pre-loaded test program (`09, E0, F0, ... , A0`). Translated into SAP-1 assembly language, the program executes the following sequence:

* **Address 0x0 (`09`):** `LDA 9` - Loads the value located at memory address 9 into the Accumulator.
* **Address 0x1 (`E0`):** `OUT` - Sends the value from the Accumulator to the Output register (lights up the LEDs).
* **Address 0x2 (`F0`):** `HLT` - Halts the clock and ends execution.
* **Address 0x9 (`A0`):** Data - The raw binary value `10100000` is stored here, to be accessed by the program.

## Customizing the Program & Extensibility

* **Writing your own code:** You can easily modify the running program by editing the hex data inside the memory block (labeled as **RAM 16X8** in the schematic). 
* **Adding new instructions:** The 4-bit opcode allows for a maximum of 16 instructions. Based on the current implementation, there is room to define and add up to **7 additional custom instructions** by modifying the Microcode Controller's ROM!

## How to Run the Simulation

1. Download and install the [Digital](https://github.com/hneemann/Digital) logic simulator.
2. Clone this repository to your local machine.
3. Ensure that the `sumator_scazator_8b.dig` file (the included ALU module) is located in the same folder as the main circuit.
4. Open the `tant_1(sap_1)_var1.dig` file in Digital.
5. Press the "Start Simulation" button (the Play icon in the top toolbar).
6. You can advance the clock cycle manually using the "Clock" button for visual debugging to trace the data flow on the bus during each T-state, or you can run the clock automatically at a customized frequency.
