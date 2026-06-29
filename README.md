# Digit Recognition on FPGA using Quantized CNN

An end-to-end MNIST digit classifier running on the Digilent Basys3 FPGA. Users draw a digit on a Python GUI, which is sent over UART to a MicroBlaze soft processor that runs CNN inference and returns the predicted class.

## Overview

- **Model:** Small CNN (6,794 parameters) trained in PyTorch on MNIST — two conv layers with ReLU + max pooling, followed by two fully connected layers
- **Quantization:** Weights quantized from fp32 to int8, reducing memory from ~27KB to ~6.8KB to fit within the MicroBlaze's 32KB BRAM
- **Inference:** Forward pass written in C on MicroBlaze; all operations use integer arithmetic to avoid the software floating point overhead
- **Communication:** Python tkinter drawing app preprocesses the digit image and sends it to the FPGA via AXI UARTlite; the predicted digit is returned over the same channel

## Results

| Condition | Accuracy |
|---|---|
| Baseline fp32 (raw test images) | 41.5% |
| With deployment preprocessing (center-of-mass alignment, resize, normalize) | 97.2% |
| int8 quantized model (deployed) | 97.1% |

The preprocessing pipeline — cropping to bounding box, scaling to 20×20, centering on a 28×28 canvas — was essential. Quantization cost only 0.1% accuracy.

### MAC Benchmark on MicroBlaze (N = 100,000)

| Data Type | Total Cycles | Cycles/Op |
|---|---|---|
| int8 | 9,000,053 | 90 |
| int32 | 8,500,053 | 85 |
| fp32 | 128,957,754 | 1,289 |

Integer arithmetic is ~15× faster than fp32, confirming that MicroBlaze has no hardware FPU and that int8 quantization is well-suited for soft-processor inference.

## Repository Structure

- `final_project_env/` — Xilinx SDK project (MicroBlaze C code, Verilog/VHDL sources, XDC constraints)
- `final_project_python/` — Python tkinter drawing app and UART communication scripts
- `final_report_cs152b.pdf` — Full project report

## Tech Stack

Verilog · VHDL · C · Python · PyTorch · Xilinx Vivado/SDK · MicroBlaze · AXI UARTlite · Basys3 FPGA
