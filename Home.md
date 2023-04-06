# AHB-lite protocol: Overview
The AHB-lite protocol is a bus interface designed for high-performance synthesizable designs. It allows for high-bandwidth operation and supports a single bus master. Originally, the AHB-lite protocol used a slave-to-master multiplexer and one address decoder to make up the bus interconnect logic. The multiplexer sends the corresponding slave output data back to the master while the decoder keeps track of the address from the master to select the proper slave.

However, in our implementation of the AHB-lite bus protocol, we modified this by using slave-to-master OR gates instead of a multiplexer to route output data back to the master. This simplifies the implementation and can make it more efficient. Instead of adding a decoder module in the implementation, we have identified each slave by a base address that uniquely specifies the required slave.

# AHB-lite protocol: Operation
The operation of the protocol begins with the master driving the address and control signals to initiate a transfer. These signals provide information about the transfer's address, direction, and width. The write data bus transfers data from the master to a slave, while the read data bus moves data from a slave to the master.

Each transfer consists of two phases: the address phase and the data phase. The address phase includes one address and control cycle, while the data phase consists of one or more cycles of data. During the address phase, all slaves must be able to sample the address because a slave cannot request that the address phase be prolonged.

However, a slave can use the HREADY signal to ask the master to extend the data phase. When the HREADY signal is LOW, this introduces wait states into the transfer, giving the slave more time to supply or sample data. At the end of each transfer, the slave uses HRESP to report whether a transfer was successful (when the signal is LOW) or unsuccessful (when the signal is HIGH).

In the AHB-lite protocol, the read and write operation is identified by the HWRITE signal. When this signal is HIGH, it indicates a write operation, while when it is LOW, it indicates a read operation. It is essential that all unselected slaves send zero output data to the OR gates for the RTL to work correctly.




































# How to add a new slave 

 1. Create a new module that acts as an interface for the new slave:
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

 2. Creates another new module. This module implementation mainly depends on how many input bits does the slave want and the same goes for the output. If the number of input bits is greater than 32 bits, which is the maximum that the bus can hold, this module will be needed to collect the whole required input bits and then send it to the slave.
    1. Takes as an input the write, read, and write data signals and the read data as an output.
    2. It must have two blocks: one for the write operation and one for the read operation.
    3. If necessary, this module instantiates the slave class. However, if the slave port signal already takes in the input the write and read enables and takes as input 32 bits, this class may not be needed. If the slave is not instantiated in this module, it must be instantiated in the interface module of the slave.
 3. Open the Chip_Core module and modify some parameters.
    1.Add `Hready`, `Hresp`, and `Hready `signals for the new output slave in the chip_core. Add the read data of the new slave to the OR gate, and do the same for the ready and response signals.
    2. Instantiate the interface module of the new slave in the chip_core module.
 4. Open the chip_core_header and add the base address value of the new slave.
 5. Open chip_core_tb and add test cases to test the new slave.