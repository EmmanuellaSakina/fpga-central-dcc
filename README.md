---
title: 'FPGA : FIELD-PROGRAMMABLE GATE'

---

## FPGA : FIELD-PROGRAMMABLE GATE ARRAY

### Project : Central DCC (Digital Command Control) on FPGA

The goal of this project is to set a **central DCC system** to control model electric trains using an FPGA. A user inputs commands on the FPGA, which are then sent as DCC frames to the train. 
First, the central DCC architecture is described in VHDL. Then, it is transformed into an **IP** (Intellectual Property) core to be used in a **Microblaze-based system**. The microblaze is a softcore processor implemented on FPGA boards. 
This project follows a **hardware/Software co-design** approach. A detailed project report and subject brief are provided for technical reference. 

***
### Technologies used
* **VHDL** for the hardware description of the central DCC architecture.
* **Vivado** for simulation, synthesis and implementation of the central DCC system
* **Vitis** for software development and IP configuration
* **Basys3 FPGA board**
* **Model electric trains** and a complete **analog electronic platform**

***
### Project Structure
The project is organised as follows:
* `hw_ip/` directory contains: 
    * `hardware/`: VHDL description of the central DCC architecture
    * `ip/`: VHDL files for custom IP core
* `sw/` : software configuration (C code for controlling the train via Vitis)
* `constr/`: constraints files (.xdc)
* `test_bench/`: VHDL testbenches for verifying the architecture. 

***
### Before building the project
Ensure the following tools and hardware are available:
* `Vivado` installed 
* `Vitis` installed
* Basys3 FPGA board (or another FPGA bord. In this case, update the constraints file.)*
* Model train platform : if unavailable, an oscilloscope can be used to verify if the DCC frames are correctly transmitted.

***
### How to run the project 

#### Testing the Central DCC Hardware Architecture
To verify that commands are correctly sent to the trains : 

* Open Vivado and create a new project 
* Connect the Basys3 board to your computer
* Add the source files from `hw_ip/hardware` and the constraints from `constr/`.
* Add the tests files from `test_bench` if you want to simulate components or the full system before the synthesis
* Run synthesis on `hw_ip/hardware/TOP.vhd` file
* Run implemantation and generate the bitstream
* Connect the Basys3 to the small trains plateform
* Use the switches to send commands to the train: see the project report for details.

#### Testing the Central DCC IP Core

To test the system using the IP in a hardware/software co-design: 

* Open Vivado and create a new project 
* Connect the Basys3 board to your computer
* Add the source files from `hw_ip/hardware` and the constraints file.
* Create the IP using
    *  `hw_ip/ip/centrale_dcc_v1_0.vhd` file
    *  `hw_ip/ip/centrale_dcc_v1_0_S00_AXI.vhd` for the AXI wrapper.
* Open Vitis to develop the software part of the project.
* Load and edit `sw/logiciel.c` as needed
* Run synthesis and implementation in Vivado, generate the bitstream.
* Program the FPGA and rn the software via Vitis
* Connect the Basys3 to the train plateform
* Use the switches to control the trains: switch-to-command mapping is defined in `sw/logiciel.c`.

***
### Provided by the instructor 

The following components were provided by the course instructor:
* The `constr/Basys-3-Master.xdc` constraint file for Basys3.
* Some VHDL components in `hw_ip/hardware/` directory :
    * `Compteur_Tempo.vhd` 
    * `Diviseur_Horloge.vhd`
* Model train hardware platform

***
### Collaborations

This project was developed by a two-person team.
Both team members contributed to the following aspects:
* Central DCC architecture design
* IP core development
* Hardware/software co-design and integration

