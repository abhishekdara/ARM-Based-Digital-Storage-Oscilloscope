# ARM-Based Digital Storage Oscilloscope

An educational low-frequency Digital Storage Oscilloscope (DSO)
developed using the NXP LPC1768 ARM Cortex-M3 microcontroller,
Embedded C, and Python.

Developed as a Microprocessor Lab mini project at
MIT Manipal, Department of Electronics and Communication Engineering.

## Project Overview

The system acquires analog input through the microcontroller's ADC,
stores the captured samples, and transfers them to a computer through
serial communication. A Python application displays the captured
waveform, while a 16×2 LCD provides local readings and capture status.

## Report and Demonstration

- [Read the project report](DSO_Project_Report_Public.pdf)
- [View or download the demonstration video](DSO_Demo_MPP.mp4)

The demonstration shows the assembled prototype, button interaction,
LCD readings, and waveform visualization in Jupyter Notebook.

## Tools Used

- NXP LPC1768 microcontroller
- Embedded C and Keil µVision
- Flash Magic
- Python / Jupyter Notebook
- PySerial, NumPy, and Matplotlib

## Current Repository Status

The project report and demonstration video are available.
The final Embedded C firmware, Keil project files, and Python
source code will be added later.

## Limitations

This is an educational prototype, not a calibrated measurement
instrument. Noise and spikes were observed in captured waveforms.
Sampling-rate accuracy and trigger repeatability were not
independently verified.

## Team

- Shreya Shrikar Kini
- Pranav Bijurkar
- Sri Lalith Kumar Abhishek Dara
- Aditi
