# Hi, I'm Hyunwoo Kang 👋

I design and evaluate **RISC-V soft processors**, from instruction-level datapaths to FPGA-based SoCs and RTOS execution.

My main interest is not only making a processor "work," but understanding **why each microarchitectural choice changes timing, resource usage, and software behavior**.

> *"정보는 경쟁력이지만, 필요해 찾아온 이들에게 값을 매겨서는 안 된다."*

---

## 🏆 Milestones

| Year | Achievement |
|------|-------------|
| **2025** | 📄 **ISOCC 2025** — *"BASIC_RV32s: An Open-Source Microarchitectural Roadmap for RISC-V RV32I"* (Oral Presentation, [IEEE Xplore](https://ieeexplore.ieee.org/document/11329889)) |
| **2025** | 🌟 Listed in the official [**riscv/learn**](https://github.com/riscv/learn) repository as an advanced learning resource |
| **2025** | 🎯 Achieved **1.09 DMIPS/MHz** @ 50 MHz with 5-stage RV32I pipeline |
| **2026** | ⚡ Scaled to **100 MHz** with 8-stage pipeline, RV64IM extension |
| **2026** | 🖥️ Successfully ported **FreeRTOS** to custom RV64 SoC with HDMI & keyboard |

---

## 🧠 What I Work On

### RISC-V CPU Microarchitecture

* RV32I / RV32IM / RV64I / RV64IM soft processor design
* 5-stage to deeper 6/7/8-stage pipeline exploration
* Hazard detection, forwarding, branch prediction, trap/exception handling
* Machine-mode CSR implementation for bare-metal and RTOS support
* Multiplier/divider integration and RV64 word-operation behavior

### FPGA SoC Design

* FPGA implementation using **Vivado** on Artix-7 XC7A200T (Digilent Nexys Video)
* UART-based MMIO, instruction/data memory organization, timer interrupt logic
* Timing closure experiments across different pipeline depths and clock targets
* Practical debugging with simulation, waveform analysis, synthesis, and implementation reports

### Embedded RTOS on Custom RISC-V Cores

* FreeRTOS porting on custom RV32/RV64 soft processors
* CLINT-style timer interrupt support (64-bit unified mtime/mtimecmp)
* Context-switch path, trap-frame handling, and scheduler behavior analysis
* RTOS latency benchmarking using Rhealstone-inspired microbenchmarks

### Performance Evaluation

* Dhrystone and CoreMark benchmarking on FPGA
* DMIPS/MHz and CoreMark/MHz efficiency analysis
* Resource and power comparison between RV32 and RV64 SoC configurations
* Throughput vs. frequency vs. pipeline-depth trade-off studies

---

## 🚀 Featured Projects

### [Piveline: RV-RTOS8](https://github.com/Piveline/rv-rtos8)

A custom RISC-V soft processor project focused on running **FreeRTOS on deeper pipelined RV32/RV64 cores**, developed as a 5-person team at Sangmyung University.

Key topics:

* 8-stage RISC-V pipeline with HDMI and keyboard peripherals
* RV32 vs. RV64 RTOS behavior comparison
* Machine-mode trap and interrupt handling
* FreeRTOS context switching on custom hardware
* Rhealstone-style latency evaluation

### [RISC-KC](https://github.com/RISC-KC)

An open-source RISC-V processor design series for learning, experimentation, and reproducible microarchitectural evaluation. Built on two core projects:

* **[basic_RV32s](https://github.com/RISC-KC/basic_rv32s)** — A step-by-step RV32I processor roadmap from single-cycle to 5-stage pipeline with hazard forwarding, dynamic branch prediction, and exception handling. Achieved **1.09 DMIPS/MHz** @ 50 MHz on Artix-7. Listed in the official [riscv/learn](https://github.com/riscv/learn) repository and published at [ISOCC 2025](https://ieeexplore.ieee.org/document/11329889).
* **[IMA_make_RV64](https://github.com/RISC-KC/ima_make_rv64)** — Extension of basic_RV32S to RV64IM with deeper 6/7/8-stage pipelines targeting **100 MHz**. Covers M-extension integration, 64-bit datapath conversion, synchronous BRAM-compatible memory design, and multi-level forwarding across extended pipeline stages.

Key topics:

* Incremental processor design (single-cycle → multi-cycle → 5-stage → 6/7/8-stage pipeline)
* RV32I → RV32IM → RV64IM ISA extension scaling
* FPGA timing closure, BRAM inference, and resource analysis
* Bare-metal firmware and benchmark execution (Dhrystone, CoreMark)

### [RV-IM100](https://github.com/T410N/RV-IM100)

A microarchitectural study on RISC-V ISA extension, datapath width, and pipeline depth trade-offs in FPGA-based soft processors — covering **10 variants** targeting 100 MHz.

Key topics:

* RV32I → RV32IM → RV64IM evolution across 5- to 8-stage pipelines
* Pipeline depth scaling and timing closure methodology
* Performance, resource, and power trade-off analysis
* Dhrystone/CoreMark-based evaluation

---

## 🛠️ Tools & Technologies

![RISC-V](https://img.shields.io/badge/RISC--V-283272?style=for-the-badge&logo=riscv&logoColor=white)
![Verilog](https://img.shields.io/badge/Verilog-HDL-blue?style=for-the-badge)
![Vivado](https://img.shields.io/badge/Xilinx-Vivado-orange?style=for-the-badge)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-RTOS-green?style=for-the-badge)
![C](https://img.shields.io/badge/C-Firmware-00599C?style=for-the-badge&logo=c&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Development-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)

---

## 🧩 Representative Research Themes

```text
RISC-V ISA extension       RV32I → RV32IM → RV64IM
Pipeline scaling           5-stage → 6-stage → 7-stage → 8-stage
FPGA implementation        Timing closure, BRAM inference, resource analysis
RTOS support               CLINT timer, trap handling, context switching
Benchmarking               Dhrystone, CoreMark, Rhealstone-style latency tests
```

---

## 🌱 Background

Started as a high school student who loved building computers — founded **현우의 컴퓨터 공방**, a community that grew to **~1,300 members**. That curiosity about hardware led to a deeper question: *"Why doesn't Korea have its own CPU?"*

Studied CPU architecture during military service, built my first RISC-V processor before discharge, and presented at ISOCC 2025 weeks after. Haven't stopped scaling since — from a 5-stage RV32I @ 50 MHz to an 8-stage RV64IM @ 100 MHz with FreeRTOS running on top.

**Long-term goal:** Founding a Korean General Purpose Processor design company.

---

## 📊 GitHub Stats

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=T410N&show_icons=true&theme=default&hide_border=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=T410N&layout=compact&hide_border=true)

---

## 📫 Contact

* GitHub: [@T410N](https://github.com/T410N)
* Email: hwctech1026@gmail.com
