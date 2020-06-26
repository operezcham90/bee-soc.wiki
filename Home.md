# Evaluation Board

The [ZC706 board](https://www.xilinx.com/products/boards-and-kits/ek-z7-zc706-g.html) has a [Zynq-7000 SoC](https://www.xilinx.com/products/silicon-devices/soc/zynq-7000.html). The Processing System (PS) has two [ARM A9](https://developer.arm.com/ip-products/processors/cortex-a/cortex-a9) CPUs and the Programmable Logic (PL) has the properties of an [Artix-7](https://www.xilinx.com/products/silicon-devices/fpga/artix-7.html) FPGA.

# Operating System (OS)

Linux can be installed in the PS. It is common to [build Linux](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18841996/Linux) for Zynq-7000 projects. But, this project is based on [Linux prebuilt images](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18842316/Linux+Prebuilt+Images). Two prebuilt versions were used:

* [Zynq 2015.2 Release](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18841837/Zynq+2015.2+Release)
* [Zynq 2016.1 Release](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18842531/Zynq+2016.1+Release)

The following files are used:

* u-boot.elf (2015.2)
* devicetree.dtb (2016.1)
* uImage (2016.1)

