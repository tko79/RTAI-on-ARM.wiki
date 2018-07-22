Overview
========

| <sub>processor     | <sub>core         | <sub>board          | <sub>Linux     | <sub>RTAI  | <sub>status      | <sub>test     |
|--------------------|-------------------|---------------------|----------------|------------|------------------|---------------|
| <sub>PXA255        | <sub>XScale       | <sub>Triton LP      | <sub>2.6.7     | <sub>3.0   | <sub>integrated  | <sub>untested |
| <sub>EP9301        | <sub>ARM920T      | <sub>Cirrus EDB9301 | <sub>2.4.21    | <sub>3.2   | <sub>integrated  | <sub>untested |
| <sub>AT91SAM926x   | <sub>ARM926EJ-S   | <sub>AT91SAM9260-EK | <sub>2.6.20.13 | <sub>3.7   | <sub>integrated  | <sub>untested |
| <sub>iMXL          | <sub>ARM920T      | <sub>SCB9328        | <sub>2.6.7     | <sub>3.7   | <sub>integrated  | <sub>untested |
| <sub>OMAP-L138     | <sub>ARM926EJ-S   | <sub>OMAP-L138 EVM  | <sub>2.6.37.6  | <sub>3.9.1 | <sub>patch       | <sub>[v1](https://github.com/tko79/RTAI-on-ARM/blob/master/boardtests/omapl138_v1_rtai3.9.1_linux2.6.37.6.log) |
| <sub>OMAP3530      | <sub>Cortex-A8    | <sub>BeagleBoard    | <sub>n.a.      | <sub>n.a.  | <sub>development | <sub>untested |
| <sub>BCM2835       | <sub>ARM1176JZF-S | <sub>RasperryPi     | <sub>n.a.      | <sub>n.a.  | <sub>development | <sub>untested |
| <sub>H3            | <sub>Cortex-A7    | <sub>OrangePi       | <sub>n.a.      | <sub>n.a.  | <sub>development | <sub>untested |

Processors
==========

OMAP-L138 (OMAP-L138 EVM)
-------------------------

![omap_l138_evm](omap_l138_evm_640x480.jpg)

generic:

- **core:**            ARM926EJ-S
- **cpu:**             OMAP-L138
- **cpu frequency:**   800 MHz
- **boards:**          OMAP-L138 EVM

versions:

- **linux:**           2.6.37.6
- **rtai:**            3.9.1
