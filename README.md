# 5-Stage RISC-V Processor Design & Simulation

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Status](https://img.shields.io/badge/status-Educational-green.svg)
![Language](https://img.shields.io/badge/language-Verilog%20%7C%20C%2B%2B-orange)

## 📖 Overview
This repository contains the design and simulation of a **32-bit 5-stage Pipelined Processor** based on the **RISC-V Instruction Set Architecture (ISA)**. 

The project focuses on understanding computer architecture fundamentals by implementing the classic instruction lifecycle: **Fetch, Decode, Execute, Memory, and Write-Back**. It includes advanced features such as hazard detection and a custom-built cache simulator to analyze memory performance.

## 🚀 Key Features

### Processor Core
* **5-Stage Pipeline:** Implements IF, ID, EX, MEM, WB stages.
* **Hazard Handling:** * **Data Hazards:** Solved using Forwarding Unit (Bypassing) and Stalling.
    * **Control Hazards:** Handled via branch flushing mechanisms.
* **ISA Support:** Supports core integer instructions (ADD, SUB, AND, OR, SLT, BEQ, LW, SW, etc.).

### Memory Subsystem
* **Cache Simulator:** A C++/Python tool developed to analyze memory hierarchy.
* **Performance Metrics:** Calculates Hit/Miss ratios and Average Memory Access Time (AMAT).
* **Configurable Architectures:** Supports simulation of:
    * Direct Mapped Cache
    * Set-Associative Cache (2-way, 4-way)

## 🛠️ Tech Stack & Tools
* **HDL:** Verilog / SystemVerilog
* **Simulation:** ModelSim / Vivado / Verilator
* **Cache Modeling:** C++ / Python
* **ISA:** RISC-V (RV32I)

## 📂 File Structure
```text
├── src/                  # Source code for the processor (Verilog/VHDL)
│   ├── datapath/         # ALU, Register File, Muxes, PC
│   ├── control/          # Control Unit, Hazard Detection Unit
│   └── pipeline_regs/    # IF/ID, ID/EX, EX/MEM, MEM/WB registers
├── simulation/           # Testbenches and Waveforms
├── cache_sim/            # Source code for Cache Simulator (C++/Python)
├── docs/                 # Block diagrams and reports
└── README.md             # Project Documentation
