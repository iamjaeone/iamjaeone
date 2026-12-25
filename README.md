### Work

**Quest Global Korea**, Software Engineer, May 2026 to present

- Upgraded the NXP S32N5 SDK in the firmware of four ECUs, in a team of 5. Merged in-house AUTOSAR changes into the new release and debugged boot with TRACE32. All four boot and answer ping over 10BASE-T1S.
- Brought up safety processor firmware on NVIDIA DRIVE Orin, in a team of 3. Integrated the MCAL drivers and application code, flashed the SoC image from Linux, and debugged on the board with schematics and an oscilloscope.

### Projects

**[OTA update system](https://github.com/iamjaeone/fota-tc375LK)** on Infineon TC375<br>
Bootloader with an A/B flash layout. It rolls back if an update is interrupted or the new version fails to boot three times. Team of 6; I wrote all the OTA code, including the UDS and CAN TP stack and the Python update tool. Answered a [feedback request from Infineon Technologies AG](https://github.com/iamjaeone/fota-tc375LK/issues/1) on AURIX boot and flash architecture.

**[MCU drivers](https://github.com/iamjaeone/tc375LK-mcal)** on Infineon TC375<br>
PWM, ADC, CAN, DIO, PORT, and MCU drivers in C, written from the user manual and AUTOSAR specification without vendor libraries.

**[CAN and UDS monitor](https://github.com/iamjaeone/can-tool)** in the browser ([demo with simulated data](https://can-tool-demo-five.vercel.app))<br>
Shows live CAN traffic, records it to CSV, and sends CAN and UDS messages. Built with React and FastAPI, and works with PCAN and Vector hardware.

**[Autonomous parking](https://github.com/iamjaeone/autopark)** on an RC car<br>
The car drives parallel to a wall using one ultrasonic sensor, finds a space, and parks. Uses a moving average filter and derivative control on TC375. Built with one teammate.

<img src="https://raw.githubusercontent.com/iamjaeone/autopark/master/resources/autopark.gif" width="320" alt="RC car driving along a wall, finding a parking space, and backing into it">

### Tools

C, Python &nbsp;·&nbsp; TriCore, Cortex-R52, Cortex-M7 &nbsp;·&nbsp; AUTOSAR (DaVinci, EB tresos) &nbsp;·&nbsp; TRACE32, oscilloscope
