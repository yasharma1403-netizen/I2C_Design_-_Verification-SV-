# I2C_Design&Verification_SV
Overview

This project involves the design and verification of a synthesizable I2C Master and Slave controller using SystemVerilog. The implementation strictly follows the I2C protocol specifications and supports reliable serial communication through proper handling of the SDA and SCL signals. The design emphasizes correct timing, handshaking, and protocol compliance.

Design Description

The I2C controller is capable of operating in both master and slave modes. It generates and interprets start and stop conditions, handles address transmission, manages read and write operations, and controls acknowledgment signaling. The RTL is written in a fully synthesizable manner, ensuring compatibility with hardware implementation while maintaining clear and modular design structure.

Verification

A comprehensive SystemVerilog testbench was developed to verify the functionality of the I2C controller. Constrained random stimulus was used to generate diverse transaction scenarios, enabling thorough coverage of normal and corner-case behaviors. Simulation results were analyzed to confirm correct data transfer, acknowledgment handling, and robustness under varying operating conditions.

Protocol Compliance

The design was validated for strict adherence to I2C protocol timing requirements. Signal handshaking on the SDA and SCL lines was closely monitored through waveform analysis to ensure correct synchronization, setup, and hold timing for all supported transactions.

Tools and Technologies

The project was implemented using SystemVerilog and verified with industry-standard simulators such as ModelSim, Questa, or equivalent EDA tools. Functional verification techniques were applied to ensure reliable protocol behavior.
