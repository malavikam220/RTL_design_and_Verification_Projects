# Adaptive Fairness Arbitration and Timeout Recovery for an AXI4 Crossbar Interconnect

[![Language](https://shields.io)]()
[![Protocol](https://shields.io)]()
[![EDA](https://shields.io)]()

An enhanced **4×4 AMBA AXI4 Crossbar Interconnect** built in synthesizable SystemVerilog on top of the open-source [`dpretet/axi-crossbar`](https://github.com) switching fabric. This design solves bandwidth starvation, high control-plane tail latency, and unresponsive-slave bus lockups while preserving **99.9% aggregate link utilization**.

---

## Key Features & Architectural Enhancements

Rather than modifying the underlying address decoding or channel routing paths of the baseline crossbar, four lightweight hardware modules are integrated around the switching fabric:

1. **Adaptive Fairness Arbiter (`axicb_fairness_arbiter`)**
   * Sits ahead of the baseline priority/round-robin arbitration stage.
   * Tracks consecutive/repeated service events per master and detects bus monopolization when `DOMINANCE_LIMIT` (default `5`) is reached.
   * Temporarily masks (`blocked_master`) the dominant master *only* when peer masters have pending requests—eliminating starvation without introducing idle bus cycles.
2. **Configurable Write-Side Timeout Recovery (`TIMEOUT_ENABLE`)**
   * Monitors outstanding write transactions and slave `BVALID` responses.
   * Prevents indefinite bus deadlocks when a slave hangs by injecting a synthetic `DECERR` (`2'b11`) response on the `B` channel after a bounded timeout window (verified at `16` clock cycles / `160 ns`).
3. **Handshake-Accurate Request Logger**
   * Passively counts accepted `AW` and `AR` handshakes (`VALID && READY`) per master port, preventing stalled or backpressured masters from inflating traffic statistics.
4. **Burst-Aware Response Error Monitor**
   * Passively monitors `BRESP` and `RRESP` for `SLVERR` and `DECERR` faults.
   * Distinguishes per-beat read errors from transaction-level failures (counting once on `RLAST`) so multi-beat bursts do not over-report error counts.

---

## Repository Structure

```text
├── rtl/
│   ├── axicb_fairness_arbiter.sv    # Adaptive dominance-masking arbitration wrapper
│   ├── axicb_request_logger.sv      # Handshake-accurate AW/AR per-master counters
│   ├── axicb_response_monitor.sv    # Beat- and RLAST-aware SLVERR/DECERR monitor
│   ├── axicb_timeout_recovery.sv    # Configurable write-side B-channel watchdog
│   └── ...                          # Integrated dpretet/axi-crossbar fabric modules
├── tb/
│   ├── tb_adaptive_fairness.sv      # Asymmetric dual-DMA + dual-CPU contention benchmark
│   ├── tb_baseline_rr.sv            # Baseline round-robin comparison testbench
│   └── ...                          # Integrated 4x4 crossbar & timeout fault testbenches
└── docs/
    └── architecture_diagram.png     # System integration block diagram
```

---

## Performance Benchmarks (32-bit @ 100 MHz, 1,000 Cycles)

Evaluated in AMD/Xilinx Vivado under an asymmetric high-contention workload combining **two 16-beat streaming DMA masters (`M0`, `M1` at 100% load)** with **two 1-beat latency-sensitive CPU control masters (`M2`, `M3` at 50% injection rate)**:

| Metric | Baseline Crossbar (`dpretet`) | Adaptive Crossbar (Ours) | Improvement / Impact |
| :--- | :---: | :---: | :---: |
| **Aggregate Bus Throughput** | 399.60 MB/s (99.9%) | **399.60 MB/s (99.9%)** | **0.0% throughput loss** (no dead cycles) |
| **Starved DMA (`M1`) Throughput** | 22.00 MB/s (3 txns) | **160.80 MB/s (25 txns)** | **+630.9% throughput gain** |
| **Dominant DMA (`M0`) Throughput** | 335.20 MB/s (83.9%) | **119.20 MB/s (29.8%)** | **-64.4% throttled** (prevents monopoly) |
| **CPU (`M2`/`M3`) Mean Wait Latency** | 15.55 cycles (155.5 ns) | **3.78 cycles (37.8 ns)** | **-75.7% latency reduction** |
| **Total Completed Transactions** | 161 | **342** | **+112.4% more transactions** |
| **Jain's Fairness Index** | 0.351 | **0.845** | **+140.9% fairness improvement** |
| **Unresponsive Slave Recovery** | Indefinite stall (No timeout) | **16 cycles (160 ns) `DECERR`** | **Bounded fault recovery** |

### FPGA Post-Synthesis Resource Utilization (Xilinx 7-Series `xc7a200t`-class @ 100 MHz)
* **Slice LUTs:** `4,020` / `134,600` (**2.99%**)
* **LUTRAM:** `868` / `46,200` (**1.88%**)
* **Flip-Flops (FFs):** `1,892` / `269,200` (**0.70%**)

---

## Getting Started (Vivado Simulation)

1. **Clone the Repository:**
   ```bash
   git clone https://github.com<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. **Create a Vivado RTL Project:**
   * Open AMD/Xilinx Vivado and create a new RTL project targeting your FPGA part (e.g., `xc7a200tfbg676-2`).
   * Add all SystemVerilog files from `rtl/` as **Design Sources**.
   * Add `tb/tb_adaptive_fairness.sv` as a **Simulation Source** and set it as the simulation top module.
3. **Run the Benchmark Simulation:**
   * Click **Run Simulation → Run Behavioral Simulation**.
   * In the Vivado Tcl Console, execute:
     ```tcl
     run all
     ```
   * View the per-master throughput (`MB/s`), average/maximum wait latency (cycles), and fairness duty-cycle report in the console output.

---

## Configuration Parameters

| Parameter | Default | Description |
| :--- | :---: | :--- |
| `MST_NB` | `4` | Number of AXI4 master interfaces |
| `SLV_NB` | `4` | Number of AXI4 slave interfaces |
| `DOMINANCE_LIMIT` | `5` | Consecutive/repeated service threshold before dominance masking activates |
| `TIMEOUT_ENABLE` | `1` | Enables write-side `B`-channel watchdog timeout recovery (`1` = enabled) |

---

## Citation & Acknowledgment

This project extends the open-source [`dpretet/axi-crossbar`](https://github.com) interconnect. If you use this architecture or benchmark setup in your research, please cite:

```bibtex
@inproceedings{abhilash2026adaptive,
  author    = {Abhilash, Tesa and M, Malavika and I, Druthi},
  title     = {Adaptive Fairness Arbitration and Timeout Recovery for an AXI4 Crossbar Interconnect},
  year      = {2026}
}
```

