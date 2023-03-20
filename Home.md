Welcome to the ASIC-AHB-lite-bus wiki!

# Table of contents 
1. [basic concepts and blocks of RTL](#concepts-and-blocks)
2. [conventions of RTL](#conventions)
3. [what is the process to add a new slave](#process-of-adding-a-new-slave)

### concepts and blocks 
* It is a bus interface that supports a single bus master and provides high-bandwidth operation.
* The bus interconnect logic consists of one address decoder and a slave -to-master OR gate.
* The required slave is selected by defining a set of base address for each slave. 
* The master starts a transfer by driving the address and control signals. These signals provide information about the address, direction, and width of the transfer.

* The rtl consists of:
 * Chip_core: it is the top class that used to insatiate all the classes. It selects the output by oring all the outputs from all the slaves 
 * UART: responsible for sending data.
 * SRAM: 
 * GPCFG: configuration register. It contains 16 defined registers. One of these is used to control the operation of SRAM signals.

* verifictaion testbench consists of:
 * chip_core_tasks: It contains the task for writing and reading data from and to UART.
 * chip_core_tb: It is used to test the overall operation of the bus.

### conventions 
* write data moves from the master to the slave and the read data moves from the slave to the master. 
* Each slave must sent zeros as an output data if not selected.
* hwrite signal when it is high indicates a write signal, when low indicates a read signal.
* hready signal when high indicate 
* hresp signal when high indicates that the transfer status is ERROR, when low indicates that the transfer status is OKAY.


### process of adding a new slave 
 

