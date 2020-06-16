# General Notes

The project was developed using a [ZC706 board](https://www.xilinx.com/products/boards-and-kits/ek-z7-zc706-g.html).

The Honeybee Search Algorithm (HSA) has been tested in other architectures such as [CPU](https://link.springer.com/chapter/10.1007/11732242_38) and [GPU](https://www.mdpi.com/2076-3417/10/6/2122).

# Testing PS

This test used Vivado HLx 2019.1, more recent versions have replaced Xilinx SDK with Vitis.

The instructions of the tutorial video ["Building a Hardware and Software Project, Targeting the Zynq ZC702 Evaluation kit"](https://www.xilinx.com/video/fpga/building-hardware-software-zc702-evaluation-kit.html) were followed.

It is not mentioned in the video, but switch SW11 should be set to JTAG mode (00000).

The result of the Hello World template was correct. A second template was used to perform peripheral tests. The results of the second test were:

```
---Entering main---


 Running ScuGicSelfTestExample() for ps7_scugic_0...
ScuGicSelfTestExample PASSED
ScuGic Interrupt Setup PASSED

Running GpioOutputExample() for axi_gpio_0...
GpioOutputExample PASSED.

 Running DcfgSelfTestExample() for ps7_dev_cfg_0...
DcfgSelfTestExample PASSED

 Running XDmaPs_Example_W_Intr() for ps7_dma_s...
Test round 0
XDmaPs_Example_W_Intr PASSED

 Running Interrupt Test  for ps7_ethernet_0...
EmacPsDmaIntrExample PASSED

 Running IicPsSelfTestExample() for ps7_i2c_0...
IicPsSelfTestExample PASSED

 Running QspiSelfTestExample() for ps7_qspi_0...
QspiPsSelfTestExample PASSED

 Running ScuTimerPolledExample() for ps7_scutimer_0...
ScuTimerPolledExample PASSED

 Running Interrupt Test  for ps7_scutimer_0...
ScuTimerIntrExample PASSED

 Running Interrupt Test  for ps7_scuwdt_0...
ScuWdtIntrExample PASSED

 Running Interrupt Test  for ps7_ttc_0...
TtcIntrExample PASSED
---Exiting main---
```

# Linux Installation

Most of the sources suggest that Linux should be cross-compiled in order to be installed on Zynq. But it is possible to use [Linux Prebuilt Images](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18842316/Linux+Prebuilt+Images), this test uses the [Zynq 2015.2 Release](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18841837/Zynq+2015.2+Release).

An SD card was formatted using FAT32 and the following files were copied to the root folder:
* zc70x/zc706/boot.bin
* uImage
* uramdisk.image.gz
* zc70x/zc706/devicetree.dtb

SW11 was set to SD program mode (00110).

![SW11](https://i.imgur.com/JvGBryX.png?1)