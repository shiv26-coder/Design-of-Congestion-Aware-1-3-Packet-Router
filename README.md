# Congestion-Aware 1×3 Packet Router with Fair Arbitration

<p align="center">
  <strong>A Verilog HDL implementation of a 1×3 packet router with FIFO-based buffering and comparative scheduling algorithms.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HDL-Verilog-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Domain-VLSI%20Design-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Architecture-1×3%20Router-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
</p>

---

## 1. Project Overview

A packet router is an essential component of digital communication systems that directs incoming data packets towards their intended destinations.

This project presents the design and implementation of a **Congestion-Aware 1×3 Packet Router using Verilog Hardware Description Language (HDL)**. The architecture consists of one input interface and three output FIFO queues, supported by destination decoding, packet buffering, arbitration and scheduling logic.

The router implements and compares two scheduling algorithms:

- **Round Robin Scheduling:** Distributes transmission opportunities among non-empty queues in a rotating order.
- **Least-Occupancy-Based Scheduling:** Selects the non-empty queue with the lowest occupancy, using a rotating tie-breaking mechanism.

The design is verified through simulation using Icarus Verilog and GTKWave. Xilinx ISE is used to examine the RTL schematic and structural organization.

The primary objective is to study how different scheduling policies influence throughput, waiting time and short-term service fairness under identical test conditions.

## 2. Project Objectives

- Design a 1×3 packet router using Verilog HDL.
- Implement three FIFO queues for packet buffering.
- Develop a destination decoder for packet routing.
- Implement Round Robin arbitration.
- Implement least-occupancy-based scheduling.
- Develop a controller to select between scheduling modes.
- Verify individual modules and the complete router using testbenches.
- Compare scheduling performance based on throughput, average waiting time and service fairness.

## 3. System Architecture

The proposed router consists of one input port and three FIFO output queues sharing a common transmission resource.

Each incoming packet is decoded using its destination field and directed to the corresponding FIFO queue. The scheduler selects an available queue based on the selected scheduling mode. The packet is transmitted when the output interface is ready.

### Architecture Diagram

![Packet Router Architecture](packet_router.png)

### RTL Hierarchy

![Router RTL Hierarchy](router_hier.png)

### FIFO Gate-Level Representation

![FIFO Gate-Level Schematic](fifo_gate.png)

## 4. Packet Format

The router uses a **16-bit packet format**.

| Bit Positions | Description |
|---|---|
| [15:14] | Destination Address |
| [13:0] | Packet Payload |

### Destination Mapping

| Destination Bits | Selected Queue | Description |
|---|---|---|
| 00 | FIFO Queue 0 | Valid destination |
| 01 | FIFO Queue 1 | Valid destination |
| 10 | FIFO Queue 2 | Valid destination |
| 11 | None | Invalid destination |

Packets with destination `11` are treated as invalid and are not stored in any of the three queues.

## 5. FIFO Queue Design

Three independent FIFO queues are implemented to temporarily store incoming packets according to their destination.

Each FIFO follows the First-In First-Out principle, ensuring that the packet entering the queue first is transmitted first.

### FIFO Specifications

| Parameter | Specification |
|---|---|
| Number of FIFO Queues | 3 |
| Data Width | 16 bits |
| FIFO Depth | 4 packets |
| Write Pointer | 2 bits |
| Read Pointer | 2 bits |
| Occupancy Counter | 3 bits |
| Status Signals | Full and Empty |

The occupancy counter tracks the number of packets currently stored in each FIFO.

## 6. Scheduling Algorithms

### 6.1 Round Robin Scheduling

Round Robin scheduling selects queues in a rotating priority order.

A priority pointer determines which queue is checked first. After a successful packet transmission, the priority moves to the next queue.

If the selected queue is empty, the scheduler checks the remaining queues until a non-empty queue is found.

**Key characteristics:**
- Rotating priority-based selection.
- Skips empty queues.
- Provides predictable service distribution.
- Helps prevent continuous preference for a single queue.

### 6.2 Least-Occupancy-Based Scheduling

The least-occupancy scheduler selects the non-empty queue with the lowest number of stored packets.

The scheduler compares the occupancy values of the three FIFO queues and selects the queue with minimum non-zero occupancy.

A rotating tie-breaking mechanism is used when multiple queues have equal occupancy.

**Key characteristics:**
- Occupancy-aware queue selection.
- Considers the number of waiting packets.
- Uses rotating tie-breaking.
- May produce unequal service distribution depending on traffic conditions.

### 6.3 Router Controller

The router controller selects the scheduling algorithm using a mode input.

| Mode | Scheduling Algorithm |
|---|---|
| 0 | Round Robin |
| 1 | Least-Occupancy-Based |

The selected scheduler generates queue-selection and output-valid information. The selected FIFO is read only when the output is ready to accept the packet.

## 7. RTL Module Description

The complete design is divided into seven Verilog modules.

| Module | Function |
|---|---|
| `fifo.v` | Implements a 16-bit FIFO with depth four |
| `destination_decoder.v` | Decodes packet destination bits |
| `router_queues.v` | Connects the decoder and three FIFO queues |
| `round_robin_arbiter.v` | Implements rotating priority-based queue selection |
| `congestion_scheduler.v` | Selects the non-empty queue with least occupancy |
| `router_controller.v` | Selects between the two scheduling modes |
| `router_top.v` | Integrates all modules into the complete router |

## 8. Verification and Testbenches

The design is verified using eight testbench modules covering individual components and complete system behaviour.

| Testbench | Verification Purpose |
|---|---|
| `fifo_tb.v` | FIFO reset, read, write and status operations |
| `decoder_tb.v` | Destination decoding |
| `router_queues_tb.v` | Packet distribution among FIFO queues |
| `scheduler_tb.v` | Round Robin scheduling |
| `congestion_scheduler_tb.v` | Least-occupancy scheduling |
| `router_controller_tb.v` | Scheduling mode selection |
| `router_top_tb.v` | Complete router functionality |
| `performance_tb.v` | Performance comparison of both algorithms |

## 9. Simulation and Development Tools

| Tool | Purpose |
|---|---|
| Verilog HDL | RTL design and implementation |
| Visual Studio Code | Writing and editing Verilog code |
| Icarus Verilog | Compilation and functional simulation |
| GTKWave | Simulation waveform analysis |
| Xilinx ISE | RTL schematic generation and design analysis |

### Simulation Workflow

1. Develop the individual Verilog modules.
2. Verify FIFO operations and destination decoding.
3. Test queue distribution and scheduling algorithms.
4. Integrate the modules using the router controller.
5. Simulate the complete router using the top-level testbench.
6. Analyse simulation waveforms using GTKWave.
7. Examine the RTL schematic using Xilinx ISE.

### Running Simulations

The following is a general Icarus Verilog command pattern. Include the required RTL dependencies and the selected testbench:

```bash
iverilog -g2012 -o router_sim <RTL_FILES> <TESTBENCH_FILE>
vvp router_sim
```

To inspect a generated waveform:

```bash
gtkwave <WAVEFORM_FILE>.vcd
```

The exact source-file list and waveform filename depend on the selected testbench and simulation setup.

## 10. Performance Analysis

The performance of both scheduling algorithms is evaluated using nine packets distributed equally among the three queues.

### Comparative Results

| Performance Metric | Round Robin | Least Occupancy |
|---|---:|---:|
| Packets Transmitted | 9 | 9 |
| Throughput | 1 packet/cycle | 1 packet/cycle |
| Average Waiting Time | 85 ns | 85 ns |
| First-Three-Service Fairness Index | 1.000 | 0.333 |

### Observations

**Round Robin Scheduling**
- Distributes the first three transmission opportunities equally among the three queues.
- Achieves a short-window fairness index of 1.000.
- Provides better service distribution in the tested scenario.

**Least-Occupancy-Based Scheduling**
- Selects Queue 0 repeatedly during the first three transmission opportunities.
- Achieves a short-window fairness index of 0.333.
- Demonstrates that selecting the least-occupied queue does not automatically guarantee fair service.

### Key Finding

Both algorithms successfully transmit all nine packets and achieve the same throughput and average waiting time under the tested conditions.

However, Round Robin provides better short-term service distribution in this particular test scenario.

*Note: The reported fairness indices represent the first three service opportunities, not the fairness of the entire simulation.*

## 11. Repository Structure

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
│   └── Simulation outputs and waveforms
│
├── packet_router.png
├── router_hier.png
├── fifo_gate.png
├── fifo_gate.dot
├── packet_router.dot
├── router_gate.dot
├── router_hier.dot
├── show.dot
│
├── README.md
└── LICENSE
```

## 12. Future Scope

The proposed design can be extended through:

1. Supporting additional input and output ports.
2. Increasing FIFO depth for larger packet buffers.
3. Implementing Weighted Round Robin and Deficit Round Robin scheduling.
4. Introducing starvation-prevention mechanisms in occupancy-based scheduling.
5. Incorporating priority-based packet transmission.
6. Testing different traffic patterns and packet arrival rates.
7. Evaluating additional metrics such as latency distribution and buffer utilization.

## 13. Contributors

| Name | Role |
|---|---|
| Shivansh Misra | Project Contributor |
| Omkar Warkad | Project Contributor |
| Arpita Choudhury | Project Contributor |

**Project Guide:** Dr. Souvik Mandal  
Assistant Professor  
Department of Electronics and Communication Engineering

**Institution:**  
SRM Institute of Science and Technology, Kattankulathur

**Project Type:** VLSI Design – Mini Project  
**Date:** November 2026

## 14. References

1. W. J. Dally and B. Towles, *Principles and Practices of Interconnection Networks*, Morgan Kaufmann, 2004.
2. Y. Zhang and L. N. Bhuyan, "Deficit Round-Robin Scheduling for Input-Queued Switches," IEEE Journal on Selected Areas in Communications, 2003.
3. IEEE Standard for Verilog Hardware Description Language, IEEE Std 1364-2005.
4. [Icarus Verilog Documentation](https://steveicarus.github.io/iverilog/)
5. [GTKWave Documentation](https://gtkwave.sourceforge.net/)
6. [AMD Xilinx Documentation](https://www.xilinx.com/support/documentation.html)

---

<p align="center">
  <strong>Designed and implemented as part of the VLSI Design Mini Project.</strong>
</p>
