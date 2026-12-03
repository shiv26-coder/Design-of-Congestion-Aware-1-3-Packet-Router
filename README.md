# Design of Congestion-Aware 1×3 Packet Router with Fair Arbitration

<p align="center">
  <strong>A Verilog HDL implementation of a 1×3 packet router using FIFO buffering, Round Robin arbitration and Least-Occupancy-Based scheduling.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-Verilog%20HDL-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Domain-VLSI%20Design-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Architecture-1x3%20Packet%20Router-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-orange?style=for-the-badge" />
</p>

---

## 1. Project Overview

A packet router is an essential component of digital communication systems. It receives data packets, identifies their intended destinations and forwards them through the appropriate output path.

This project presents the design and implementation of a **Congestion-Aware 1×3 Packet Router with Fair Arbitration using Verilog Hardware Description Language (HDL)**.

The proposed architecture consists of one input interface and three independent FIFO output queues. Each incoming packet is examined by a destination decoder and stored in the corresponding FIFO queue. A scheduling mechanism selects one non-empty queue for transmission through a shared output resource.

Two scheduling techniques are implemented and compared:

- **Round Robin Scheduling:** Selects queues in a rotating priority order to distribute transmission opportunities.
- **Least-Occupancy-Based Scheduling:** Selects the non-empty queue with the lowest occupancy, using a rotating tie-break mechanism.

The complete design is verified using Icarus Verilog and GTKWave. Xilinx ISE is used to examine the RTL schematic and technology-level structure.

The performance comparison evaluates throughput, average waiting time and short-window service fairness under identical simulation conditions.

## 2. Project Objectives

The primary objectives of this project are:

1. To develop a 1×3 packet router using Verilog HDL.
2. To implement three FIFO queues for packet buffering.
3. To develop a destination decoder for identifying the intended output queue.
4. To implement Round Robin scheduling.
5. To implement Least-Occupancy-Based scheduling.
6. To develop a router controller for selecting between the two scheduling modes.
7. To verify individual modules and complete router functionality through simulation.
8. To compare scheduling algorithms based on throughput, waiting time and service fairness.

## 3. System Architecture

The proposed router consists of one input interface and three output FIFO queues sharing a common transmission resource.

The architecture contains the following major components:

- Input packet interface
- Destination decoder
- FIFO Queue 0
- FIFO Queue 1
- FIFO Queue 2
- Round Robin scheduler
- Least-Occupancy scheduler
- Router controller
- Output interface

### 3.1 Complete Router Simulation

The following screenshot presents the complete router simulation output.

![Complete Router Simulation Output](<Complete-Router%20Simulation%20Output.png>)

### 3.2 RTL Schematic

The RTL schematic illustrates the logical organisation and interconnection of the different modules in the router architecture.

![Xilinx ISE RTL Schematic](<Xilinx%20ISE%20RTL%20Schematic.png>)

### 3.3 Technology Schematic

The technology schematic provides a view of the hardware structure generated during the technology mapping process in Xilinx ISE.

![Xilinx ISE Technology Schematic](<Xilinx%20ISE%20Technology%20Schematic.png>)

## 4. Packet Format and Destination Decoding

The router uses a 16-bit packet format.

### 4.1 Packet Structure

| Bit Positions | Description |
|---|---|
| [15:14] | Destination Address |
| [13:0] | Packet Payload |

The destination decoder examines the two most significant bits and identifies the appropriate FIFO queue.

### 4.2 Destination Mapping

| Destination Bits | Selected Queue | Status |
|---|---|---|
| 00 | FIFO Queue 0 | Valid |
| 01 | FIFO Queue 1 | Valid |
| 10 | FIFO Queue 2 | Valid |
| 11 | None | Invalid |

Packets with destination bits `11` are rejected and are not stored in any of the three FIFO queues.

## 5. FIFO Queue Architecture

Three independent FIFO queues are implemented to temporarily store incoming packets according to their destination addresses.

FIFO follows the First-In First-Out principle, ensuring that the packet entering a queue first is transmitted first.

### 5.1 FIFO Specifications

| Parameter | Specification |
|---|---|
| Number of FIFO Queues | 3 |
| Data Width | 16 bits |
| FIFO Depth | 4 packets |
| Write Pointer | 2 bits |
| Read Pointer | 2 bits |
| Occupancy Counter | 3 bits |
| Status Signals | Full and Empty |

### 5.2 FIFO Operation

- **Write Operation:** Stores an incoming packet at the location indicated by the write pointer.
- **Read Operation:** Retrieves the oldest packet from the location indicated by the read pointer.
- **Full Condition:** Indicates that the FIFO has reached its storage capacity.
- **Empty Condition:** Indicates that no packet is available for reading.
- **Occupancy Counter:** Tracks the number of packets currently stored in the FIFO.

## 6. Scheduling Algorithms

Two scheduling algorithms are implemented to study how different queue-selection policies affect packet transmission.

### 6.1 Round Robin Scheduling

Round Robin scheduling selects non-empty queues in a rotating priority order.

The scheduler maintains a priority pointer that indicates which queue should be checked first. After a successful packet transmission, the priority moves to the next queue.

If the selected queue is empty, the scheduler checks the remaining queues until a non-empty queue is found.

**Characteristics:**

- Rotating priority-based selection.
- Skips empty queues.
- Distributes transmission opportunities among competing queues.
- Provides predictable service distribution.
- Helps prevent continuous preference for a single queue.

### 6.2 Least-Occupancy-Based Scheduling

The Least-Occupancy scheduler selects the non-empty queue with the lowest number of stored packets.

The scheduler compares the occupancy values of all three FIFO queues and selects the queue with the minimum non-zero occupancy.

A rotating tie-break mechanism is used when two or more queues have equal occupancy.

**Characteristics:**

- Occupancy-aware queue selection.
- Uses FIFO occupancy information.
- Selects the queue with the minimum occupancy.
- Uses rotating tie-breaking.
- Can produce unequal service distribution depending on traffic conditions.

### 6.3 Router Controller

The router controller selects the scheduling algorithm according to the mode input.

| Mode Input | Selected Algorithm |
|---|---|
| 0 | Round Robin |
| 1 | Least-Occupancy-Based |

The selected scheduler generates the queue-selection and output-valid information.

The controller ensures that the selected FIFO is read only when the output is ready to accept the packet.

## 7. RTL Module Description

The complete router is divided into seven functional Verilog modules.

| S. No. | Verilog Module | Function |
|---|---|---|
| 1 | `fifo.v` | Implements 16-bit FIFO memory with a depth of four packets. |
| 2 | `destination_decoder.v` | Decodes destination bits and identifies the appropriate queue. |
| 3 | `router_queues.v` | Connects the destination decoder with the three FIFO queues. |
| 4 | `round_robin_arbiter.v` | Implements rotating priority-based queue selection. |
| 5 | `congestion_scheduler.v` | Selects the non-empty queue with the least occupancy. |
| 6 | `router_controller.v` | Selects between Round Robin and Least-Occupancy scheduling modes. |
| 7 | `router_top.v` | Integrates all modules to form the complete packet router. |

## 8. Verification and Testbench Design

The router is verified using eight testbench modules covering individual components and complete system functionality.

### 8.1 Testbench Modules

| S. No. | Testbench | Verification Purpose |
|---|---|---|
| 1 | `fifo_tb.v` | Tests FIFO read, write, reset and status operations. |
| 2 | `decoder_tb.v` | Verifies destination decoding. |
| 3 | `router_queues_tb.v` | Tests packet distribution among the three queues. |
| 4 | `scheduler_tb.v` | Verifies Round Robin scheduling. |
| 5 | `congestion_scheduler_tb.v` | Tests Least-Occupancy scheduling. |
| 6 | `router_controller_tb.v` | Verifies scheduling mode selection. |
| 7 | `router_top_tb.v` | Tests the complete packet router. |
| 8 | `performance_tb.v` | Compares the performance of both scheduling algorithms. |

### 8.2 Functional Test Cases

The following test cases are covered during verification:

| Test Case | Description | Expected Behaviour |
|---|---|---|
| TC1 | FIFO reset | Pointers and occupancy are initialised. |
| TC2 | FIFO write | Packet is stored correctly. |
| TC3 | FIFO full | Full flag is asserted. |
| TC4 | FIFO read | Oldest packet is retrieved first. |
| TC5 | Destination decoding | Correct queue is selected. |
| TC6 | Invalid destination | Packet is rejected. |
| TC7 | Round Robin scheduling | Queues are selected in rotating order. |
| TC8 | Least-Occupancy scheduling | Non-empty queue with minimum occupancy is selected. |
| TC9 | Router controller | Correct scheduling mode is selected. |
| TC10 | Complete router operation | Packets are routed and transmitted correctly. |

## 9. Simulation and Development Tools

| Tool | Application |
|---|---|
| Verilog HDL | RTL design and implementation |
| Visual Studio Code | Verilog source code editing |
| Icarus Verilog | Compilation and functional simulation |
| GTKWave | Simulation waveform analysis |
| Xilinx ISE | RTL schematic and technology schematic examination |

### 9.1 Simulation Workflow

1. Develop the individual Verilog modules.
2. Verify FIFO operations and destination decoding.
3. Test packet distribution among the three queues.
4. Verify both scheduling algorithms independently.
5. Integrate the modules using the router controller.
6. Run the complete router testbench.
7. Examine simulation outputs and waveforms using GTKWave.
8. Examine the RTL and technology schematics using Xilinx ISE.

### 9.2 Running the Simulation

The following commands provide a general simulation workflow using Icarus Verilog.

Compile the required RTL modules and selected testbench:

```bash
iverilog -g2012 -o router_sim rtl/*.v tb/router_top_tb.v
```

Run the compiled simulation:

```bash
vvp router_sim
```

To compile the performance testbench:

```bash
iverilog -g2012 -o performance_sim rtl/*.v tb/performance_tb.v
```

Run the performance simulation:

```bash
vvp performance_sim
```

To inspect generated waveform data:

```bash
gtkwave performance.vcd
```

The commands assume the source files are stored in the `rtl/` and `tb/` directories. The waveform filename should match the filename generated by the respective testbench.

## 10. Performance Analysis and Results

The performance of Round Robin and Least-Occupancy scheduling is evaluated using nine packets distributed equally among the three FIFO queues.

### 10.1 Simulation Conditions

| Parameter | Value |
|---|---|
| Total Packets | 9 |
| Number of Queues | 3 |
| Initial Packets per Queue | 3 |
| Output Ready | Continuously asserted |
| Scheduling Algorithms | Round Robin and Least-Occupancy |

### 10.2 Comparative Performance Results

| Performance Metric | Round Robin | Least-Occupancy |
|---|---:|---:|
| Packets Transmitted | 9 | 9 |
| Throughput | 1 packet/cycle | 1 packet/cycle |
| Average Waiting Time | 85 ns | 85 ns |
| First-Three-Service Fairness Index | 1.000 | 0.333 |

### 10.3 Performance Comparison Screenshot

The following terminal output presents the measured performance comparison of the two scheduling algorithms.

![Performance Comparison Terminal Output](<Performance%20Comparison%20Terminal%20Output.png>)

### 10.4 Results and Observations

**Round Robin Scheduling**

- Successfully transmits all nine packets.
- Distributes the first three transmission opportunities equally among the three queues.
- Achieves a short-window fairness index of 1.000.
- Provides better short-term service distribution in the tested scenario.

**Least-Occupancy-Based Scheduling**

- Successfully transmits all nine packets.
- Selects Queue 0 repeatedly during the first three transmission opportunities.
- Achieves a short-window fairness index of 0.333.
- Demonstrates that selecting the least-occupied queue does not automatically guarantee fair service.

### 10.5 Key Finding

Both scheduling algorithms achieve the same throughput and average waiting time under the tested conditions.

However, Round Robin provides better service distribution during the first three transmission opportunities.

The results indicate that queue occupancy alone does not guarantee fair service distribution. The scheduling policy and tie-breaking mechanism play an important role in determining router behaviour.

**Note:** The fairness indices represent only the first three service opportunities and should not be interpreted as the fairness of the entire simulation.

## 11. Repository Structure

The repository is organised into separate directories for RTL implementation, testbenches and simulation files.

```text
VLSI-Packet-Router/
│
├── rtl/
│   ├── fifo.v
│   ├── destination_decoder.v
│   ├── router_queues.v
│   ├── round_robin_arbiter.v
│   ├── congestion_scheduler.v
│   ├── router_controller.v
│   └── router_top.v
│
├── tb/
│   ├── fifo_tb.v
│   ├── decoder_tb.v
│   ├── router_queues_tb.v
│   ├── scheduler_tb.v
│   ├── congestion_scheduler_tb.v
│   ├── router_controller_tb.v
│   ├── router_top_tb.v
│   └── performance_tb.v
│
├── sim/
│   └── Simulation files and waveform outputs
│
├── Complete-Router Simulation Output.png
├── Performance Comparison Terminal Output.png
├── Xilinx ISE RTL Schematic.png
├── Xilinx ISE Technology Schematic.png
│
├── README.md
└── LICENSE
```

## 12. Future Scope

The proposed design can be extended through the following improvements:

1. Expand the router to support additional input and output ports.
2. Increase FIFO depth to support larger packet buffers.
3. Implement additional scheduling algorithms such as Weighted Round Robin and Deficit Round Robin.
4. Introduce starvation-prevention mechanisms into occupancy-based scheduling.
5. Incorporate priority-based packet transmission.
6. Test the router with different traffic patterns and packet arrival rates.
7. Evaluate additional performance metrics such as latency distribution and buffer utilisation.
8. Implement the design on an FPGA development board for hardware verification.

## 13. Project Contributors

| S. No. | Contributor | Registration Number |
|---|---|---|
| 1 | Shivansh Misra | RA2411004010164 |
| 2 | Omkar Warkad | RA2411004010175 |
| 3 | Arpita Choudhury | RA2411004010177 |

### Project Guide

**Dr. Souvik Mandal**  
Assistant Professor

### Institution

Department of Electronics and Communication Engineering  
SRM Institute of Science and Technology  
Kattankulathur, Tamil Nadu, India

**Project Type:** VLSI Design Mini Project  
**Submission Period:** November 2026

## 14. References

1. W. J. Dally and B. Towles, *Principles and Practices of Interconnection Networks*, Morgan Kaufmann, 2004.
2. Y. Zhang and L. N. Bhuyan, "Deficit Round-Robin Scheduling for Input-Queued Switches," IEEE Journal on Selected Areas in Communications, vol. 21, no. 4, 2003.
3. IEEE, *IEEE Standard for Verilog Hardware Description Language*, IEEE Std 1364-2005, 2006.
4. [Icarus Verilog Documentation](https://steveicarus.github.io/iverilog/)
5. [GTKWave Documentation](https://gtkwave.sourceforge.net/)
6. [AMD Xilinx Documentation](https://www.xilinx.com/support/documentation.html)

---

<p align="center">
  <strong>Designed and implemented as part of the VLSI Design Mini Project.</strong>
</p>

<p align="center">
  Department of Electronics and Communication Engineering
</p>
