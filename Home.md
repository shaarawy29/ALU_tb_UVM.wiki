
# Table of contents 
1. [AHB-lite protocol](#about-AHB--lite-protocol)
2. [Operation](#Operation)
3. [Basic implemented modules](#Basic-modules)
4. [The process of adding a new slave](#process-of-adding-a-new-slave)

### about AHB-lite protocol
* The demands of high-performance synthesizable designs are addressed by the AHB-Lite. It is a bus interface that allows for high-bandwidth operation and supports a single bus master. Originally in the AHB-lite protocol is uses a slave-to-master multiplexor and one address decoder to make up the bus interconnect logic. The multiplexor sends the corresponding slave output data back to the master while the decoder keeps track of the address from the master to select the proper slave. In our code we modified the implementation of the AHB-lite bus protocol by using slave-to-master OR gates instead of multiplexer to route output data back to the master. Instead of adding a decoder module in the implementation, we have identified each slave by a base address that uniquely specify the required slave.   

### Operation
* The operation of the protocol starts by driving the address and control signals to initiate a transfer by the master. These signals give information about the transfer's address, direction, and width. The write data bus moves data from the master to a slave, and the read data bus moves
data from a slave to the master. Every transfer consists of address phase(one address and control cycle) and data phase(one or more cycles of data).
All slaves must be able to sample the address during this time because a slave cannot request that the address phase be prolonged. However, a slave can use HREADY to ask the master to extend the data phase. When LOW, this signal introduces wait states into the transfer, giving the slave more time to supply or sample data. At the end of each transfer the slave uses HRESP to report whether a transfer was successful(when signal is LOW) or unsuccessful(when signal is HIGH). All unselected slaves must sent zero output data to the OR gates for the RTL to work properly. The read and write operation is identifies by HWRITE signal, when it is High indicates a write operation while when it is low indicates a read operation.

### Basic modules
* The RTL consists of:
   * Chip_core: It is the top module. This module is responsible for instantiating all the other modules and it is responsible for selecting the output data by ORing all the output data from all the salves. As we mentioned earlier all the unselected salves must sent zeros if not selected for the operation to work properly.   
   * UART: This module is mainly responsible for sending and receiving data. It sits as master on the bus matrix.
   * SRAM: It is a single port RAM. Its size is 32x8192. In the module is can either instantiate a FPGA synthesis design or an ASIC design.
   * GPCFG :General configuration register. It contains of 256 defined registers but only 16 of them are defined. It can be used to control some of the operation of the other salves by sending control signals directly to them. For example, one of these control registers is used to control the operation of SRAM signals.

* verifictaion testbench consists of:
  * chip_core_tasks: It contains a set of tasks for writing and reading data from and to UART. These tasks can write or read data from 32 bits up to 2048 bits.
  * chip_core_tb: This module is responsible for testing the overall operation of the bus by testing each slave separately with write and read operation.

### process of adding a new slave 
 1. create a new module that acts as an interface for the new slave.
    1. This module gets instantiated at the Chip_Core
    2. This module takes as in input the AHB-lite master port signals and the input from the configuration register if needed.
    3. It declares the base address parameter of the slave. The base address is unique for each slave.
    4. Add "Identify valid transaction" block. This block indicates if this is the selcted slave and if the operation is read or write.
       >` assign valid_trans  = hready & hsel & (haddr[31:24]== BASE_ADDR);`
         >`assign valid_wr = hready & hsel & (haddr[31:24]== BASE_ADDR) &  hwrite & ~dec_err;`
          >`assign valid_rd = hready & hsel & (haddr[31:24]== BASE_ADDR) & ~hwrite & ~dec_err;`
  * In this class it set the write and read enables
  * Add a block that is used to read the data send from the slave and connected it to the bus 
 2. open the Chip_Core module 
  * Add the read, response, ready signals in the chip_core. The read data of the new slave must be added to the OR gate. the same as well for the ready and response signals.
  * insatiate the module of the new slave (interface) in the chip_core module.
 

