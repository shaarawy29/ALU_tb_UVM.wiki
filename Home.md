# AHB-lite protocol: Overview
The AHB-lite protocol is a bus interface designed for high-performance synthesizable designs. It allows for high-bandwidth operation and supports a single bus master. The original AHB-lite protocol used a slave-to-master multiplexer and one address decoder to make up the bus interconnect logic. The multiplexer sends the corresponding slave output data back to the master, while the decoder keeps track of the master's address to select the appropriate slave.

However, in our implementation of the AHB-lite bus protocol, we modified this by using slave-to-master OR gates instead of a multiplexer to route output data back to the master. This simplifies the implementation and can make it more efficient. Rather than using a decoder module, we uniquely identify each slave by a base address.

# AHB-lite protocol: Operation

The operation of the protocol begins with the master driving the address and control signals to initiate a transfer. These signals provide information about the transfer's address, direction, and width. The write data bus transfers data from the master to a slave, while the read data bus moves data from a slave to the master.

Each transfer consists of two phases: the address phase and the data phase. The address phase includes one address and control cycle, while the data phase consists of one or more cycles of data. During the address phase, all slaves must be able to sample the address because a slave cannot request that the address phase be prolonged.

However, a slave can use the `HREADY` signal to ask the master to extend the data phase. When the `HREADY` signal is LOW, this introduces wait states into the transfer, giving the slave more time to supply or sample data. At the end of each transfer, the slave uses `HRESP` to report whether a transfer was successful (when the signal is LOW) or unsuccessful (when the signal is HIGH).

In the AHB-lite protocol, the read and write operation is identified by the `HWRITE` signal. When this signal is HIGH, it indicates a write operation, while when it is LOW, it indicates a read operation. It is essential that all unselected slaves send zero output data to the OR gates for the RTL to work correctly.

# Modules Implementation
In this section, we will discuss the implementation of the basic modules of the AHB-lite bus protocol.

   * ### Chip_core Module: 
The chip_core module is the top module of the design. It is responsible for instantiating all the other modules and for selecting the output data by ORing all the output data from all the slaves. As mentioned earlier, all the unselected slaves must send zeros if not selected for the operation to work properly.
   * ### UART Module:
The UART module is responsible for sending and receiving data. It acts as the master on the bus matrix.
   * ### SRAM Module:
The SRAM module is a single-port RAM. Its size is 32x8192. In the module, it can either instantiate an FPGA synthesis design or an ASIC design.
   * ### GPCFG Module:
The GPCFG module is the general configuration register. It contains 256 defined registers, but only 16 of them are defined. It can be used to control some of the operations of the other slaves by sending control signals directly to them. For example, one of these control registers is used to control the operation of the SRAM signals.

   * ### Signal Instantiation Template for Any Implemented Slave will be as Follows:
  
```verilog
module ahb_lite_slave
(
  input         hclk,           // Clock input
  input         hresetn,        // Active low reset input
  input  [31:0] haddr,          // Address bus from AHB-lite master
  input         hsel,           // Slave select signal
  input         hwrite,         // Write signal
  input  [31:0] hwdata,         // Write data from AHB-lite master
  output [31:0] hrdata,         // Read data to AHB-lite master
  output        hready,         // Slave ready signal
  output        hresp           // Response signal indicating transfer success/failure
);
```
Each signal in this template serves a specific purpose in the AHB-lite protocol:

`hclk`: Clock input used to synchronize the operation of the slave with the master.<br />
`hresetn`: Active low reset input used to reset the slave and put it in a known state.<br />
`haddr`: Address bus from the master that provides the address of the register to be accessed.<br />
`hsel`: Slave select signal used to indicate that the slave is selected for the current transaction.<br />
`hwrite`: Write signal used to indicate that a write transaction is taking place.<br />
`hwdata`: Write data from the master to be written to the register.<br />
`hrdata`: Read data from the register to be sent back to the master.<br />
`hready`: Slave ready signal used to indicate that the slave is ready to accept a transaction.<br />
`hresp`: Response signal indicating whether the transaction was successful (0) or not (1).<br />

These signals are used by the master and the slave to communicate and perform read/write transactions.

## Verification Testbench
   * ### Chip_core_tasks:
The chip_core_tasks module contains a set of tasks for writing and reading data from and to UART. These tasks can write or read data from 32 bits up to 2048 bits.

   * ### Chip_core_tb:
The chip_core_tb module is responsible for testing the overall operation of the bus by testing each slave separately with write and read operations.

# Steps for adding a new slave

### Step 1: Create a new interface module

The first step is to create a new module that acts as an interface for the new slave. This module will be responsible for handling the communication between the master and the slave.

To create the interface module, follow these steps:
  1. Instantiate this module at the Chip_Core level.
  2. The module should take the AHB-lite master port signals as input, as well as any necessary inputs from the configuration register.
  3. Declare the base address parameter of the slave. Each slave has a unique base address.
  4. Add an "Identify valid transaction" block. This block indicates whether the slave has been selected and if the operation is read or write.<br />
      ` assign valid_trans  = hready & hsel & (haddr[31:24]== BASE_ADDR);`<br />
      ` assign valid_wr = hready & hsel & (haddr[31:24]== BASE_ADDR) &  hwrite & ~dec_err;`<br />
      `assign valid_rd = hready & hsel & (haddr[31:24]== BASE_ADDR) & ~hwrite & ~dec_err;`<br />
  5. Add a "Get read data" block. This block is used to place read data on the bus to be sent to the Chip_Core for selection to output.
  6. Add a "Generate hresp and hready" block. This block is used to set the `hresp` and `hready `signals, indicating whether the transfer was successful and whether the slave is ready for more data. <br />
```verilog
assign dec_err = 1'b0;
always @ (posedge hclk or negedge hresetn) begin
   if (hresetn == 1'b0) begin
    hready <= 1'b1;
    hresp  <= 1'b0;
    end
   else if (dec_err == 1'b1) begin
    hready <= 1'b0;
    hresp  <= 1'b1;
   end
   else begin
    hready <= 1'b1;
    hresp  <= ~hready;
 end
end
```
### Step 2: Create a new module for input and output

The second step is to create another new module. This module's implementation mainly depends on how many input bits the slave wants and how many output bits it requires.

If the number of input bits is greater than 32 bits, which is the maximum that the bus can hold, this module will be needed to collect all the required input bits and then send them to the slave.

To create this module, follow these steps:
  1. Takes as an input the write, read, and write data signals and the read data as an output.
  2. It must have two blocks: one for the write operation and one for the read operation.
  3. If necessary, this module instantiates the slave class. However, if the slave port signal already takes in the input the write and read enables and takes as input 32 bits, this class may not be needed. If the slave is not instantiated in this module, it must be instantiated in the interface module of the slave.

### Step 3: Modify the Chip_Core Module

Open the Chip_Core module and modify some parameters:
  1. Add `Hready`, `Hresp`, and `Hready `signals for the new output slave in the chip_core. Add the read data of the new slave to the OR gate, and do the same for the ready and response signals.
  2. Instantiate the interface module of the new slave in the chip_core module.

### Step 4: Update the Chip_Core_Header
Open chip_core_header and add the base address value of the new slave. This will enable the master module to access the new slave module.

### Step 5: Add Test Cases in Chip_Core_Tb
Open chip_core_tb and add test cases to test the new slave. The test cases should exercise the new slave module by writing and reading data, and verifying the results.

### Step 6: Simulate the Design
Simulate the design using a Verilog simulator to verify that the new slave module is working correctly. Debug any issues that arise during the simulation.