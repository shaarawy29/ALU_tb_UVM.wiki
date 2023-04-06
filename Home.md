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