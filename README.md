### Work

**Quest Global Korea**, Software Engineer, May 2026 to present

- Upgraded the NXP S32N5 SDK on four ECUs in 3 weeks of a 2-month contract. Merged the new SDK into the firmware and debugged boot and reset errors with TRACE32.
- Brought up safety processor firmware on NVIDIA DRIVE Orin in 2.5 months of a 4-month contract. Migrated the firmware to a new Vector AUTOSAR package (SIP), flashed the SoC image from Linux, and debugged on the board with schematics and an oscilloscope.

### Projects

**[OTA update system](https://github.com/iamjaeone/fota-tc375LK)** on Infineon TC375<br>
Bootloader with an A/B flash layout. It rolls back if an update is interrupted or the new version fails to boot three times. I wrote all the OTA code, including the UDS and CAN TP stack and the Python update tool. Infineon reached out with positive feedback on the level of integration and asked about a TC4x port ([GitHub issue #1](https://github.com/iamjaeone/fota-tc375LK/issues/1)).

**[MCU drivers](https://github.com/iamjaeone/tc375LK-mcal)** on Infineon TC375<br>
PWM, ADC, CAN, DIO, PORT, and MCU drivers in C, written from the user manual and AUTOSAR specification without vendor libraries.

**[CAN and UDS monitor](https://github.com/iamjaeone/can-tool)** in the browser ([demo with simulated data](https://can-tool-demo-five.vercel.app))<br>
Shows live CAN traffic, records it to CSV, and sends CAN and UDS messages. Built with React and FastAPI, and works with PCAN and Vector hardware.

**[Autonomous parking](https://github.com/iamjaeone/autopark)** on an RC car<br>
The car drives parallel to a wall using one ultrasonic sensor, finds a space, and parks. Uses a moving average filter and derivative control on TC375. Built with one teammate.

### Tools

C, Python &nbsp;·&nbsp; NXP S32N5, NVIDIA Orin, Infineon TC375 &nbsp;·&nbsp; AUTOSAR (DaVinci, EB tresos) &nbsp;·&nbsp; TRACE32, oscilloscope
