# Evaluation Board and Development Tools

The [ZC706 board](https://www.xilinx.com/products/boards-and-kits/ek-z7-zc706-g.html) has a [Zynq-7000 SoC](https://www.xilinx.com/products/silicon-devices/soc/zynq-7000.html). The Processing System (PS) has two [ARM A9](https://developer.arm.com/ip-products/processors/cortex-a/cortex-a9) CPUs and the Programmable Logic (PL) has the properties of an [Artix-7](https://www.xilinx.com/products/silicon-devices/fpga/artix-7.html) FPGA. [Vivado HLx 2017.3](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vivado-design-tools/archive.html) can target the ZC706 board and uses legacy [Xilinx SDK](https://www.xilinx.com/products/design-tools/embedded-software/sdk.html) instead of Vitis.

# Reconfigurable Hardware

### ZYNQ7 PS

This block automatically sets the connections of the PS. The normal clock frequency is 50MHz but this project uses the maximum frequency (250MHz). The maximum CPU clock frequency of 800MHz is used.

### AXI GPIO

[AXI GPIO](https://www.xilinx.com/support/documentation/ip_documentation/axi_gpio/v2_0/pg144-axi-gpio.pdf) allows communication between PS and PL. It can be used either as input or output, the OS can read or write on physical memory addresses. 

### CORDIC IP

The [CORDIC IP core](https://www.xilinx.com/support/documentation/ip_documentation/cordic/v6_0/pg105-cordic.pdf) implements several geometric and trigonometric operations. In this case it is used to compute the square root of an integer.

### Block Design

This design computes the [Sobel operator](https://en.wikipedia.org/wiki/Sobel_operator).

The PS sends 8 integers to the PL. These integers are conected to custom IP cores for [convolution](https://github.com/operezcham90/bee-soc/blob/master/sobel/vhdl/sobel_convolution.vhd). The convolution outputs are connected to another custom IP core to [sum squares](https://github.com/operezcham90/bee-soc/blob/master/sobel/vhdl/sobel_sum_squares.vhd). Then, the square root is computed sequentially using CORDIC.

There are two signals used to coordinate with CORDIC, one indicates when the process starts and the other when the result is ready. Finally, the result is sent back to the PS.

The design uses 2,178 of  the 218,600 available LUTs (0.99%). See the full [block design](https://i.imgur.com/vwGEUTS.png).

![Block Design](https://i.imgur.com/vwGEUTS.png)

# Operating System

Linux can be installed in the PS. It is common to [build Linux](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18841996/Linux) for Zynq-7000 projects. But, this project is based on [Linux prebuilt images](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18842316/Linux+Prebuilt+Images). Two versions were used:

* [Zynq 2015.2 Release](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18841837/Zynq+2015.2+Release)
* [Zynq 2016.1 Release](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18842531/Zynq+2016.1+Release)

The following files are used:

* [u-boot.elf](https://github.com/operezcham90/bee-soc/blob/master/sobel/linux/u-boot.elf) (2015.2). This file is compatible with our [uEnv.txt](https://github.com/operezcham90/bee-soc/blob/master/sobel/linux/uEnv.txt) that forces the Linux kernel to use a physical root file system.
* [devicetree.dtb](https://github.com/operezcham90/bee-soc/blob/master/sobel/linux/devicetree.dtb) (2016.1). This file describes the external connections of the board such as the USB port.
* [uImage](https://github.com/operezcham90/bee-soc/blob/master/sobel/linux/uImage) (2016.1). This file has the correct drivers to use the hardware that is described by the devicetree.

### Boot Image

The boot image (BOOT.bin) should contain all the resources that are used to configure both the PS and PL on powerup. In this case, those files are:

* u-boot.elf
* FSBL.elf, the First Stage Boot Loader generated using Xilinx SDK.
* sobel_wrapper.bit, the FPGA configuration file generated using Vivado.

### Root File System

An SD card is used as root file system. Two partitions are created using gparted.

![gparted](https://i.imgur.com/65R54dM.png)

The root folder structure is downloaded and written to the SD card.

```
wget http://releases.linaro.org/archive/12.12/ubuntu/vexpress/linaro-precise-ubuntu-desktop-20121124-560.tar.gz
sudo tar --strip-components=3 -C /media/ubuntu/rootfs -xzpf linaro-precise-ubuntu-desktop-20121124-560.tar.gz binary/boot/filesystem.dir
ls /media/ubuntu/rootfs/
```

# Software

### Busybox Devmem

Install busybox to write directly to the memory.

```
sudo apt-get install busybox
```

Write dummy data.

```
sudo busybox devmem 0x41200000 w 0x2
sudo busybox devmem 0x41210000 w 0x8
sudo busybox devmem 0x41220000 w 0x4
sudo busybox devmem 0x41230000 w 0x6
sudo busybox devmem 0x41240000 w 0x5
sudo busybox devmem 0x41250000 w 0x3
sudo busybox devmem 0x41260000 w 0x1
sudo busybox devmem 0x41270000 w 0x9
```

Tell CORDIC to start.

```
sudo busybox devmem 0x41280000 w 0x1
```

Check if CORDIC is done.

```
sudo busybox devmem 0x41290000
```

If CORDIC is done, check the result (should be 0xA).

```
sudo busybox devmem 0x412A0000
```

### SSH

Install SSH if remote access is required.

```
sudo apt-get install openssh-server
sudo /etc/init.d/ssh start
```

Check the IP address.

```
ifconfig
```

The default user and password are linaro, linaro.

To change the root passwrod:

```
passwd
```

### GCC

```
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc g++ gcc-5 g++-5 gcc-6 g++-6
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-6 80 --slave /usr/bin/g++ g++ /usr/bin/g++-6
```

### NodeJS

Install NodeJS (GCC is needed).

```
wget https://nodejs.org/dist/latest-v9.x/node-v9.11.2-linux-armv7l.tar.gz
tar -xzf node-v9.11.2-linux-armv7l.tar.gz
cd node*
sudo cp -R * /usr/local/
node -v
npm -v
```

### Git

```
sudo apt-get install git
```

### Server Application

An image file is read and striped down to send only raw byte data. The server side uses the custom hardware design to apply the Sobel operator on the image. See the [code](https://github.com/operezcham90/bee-soc/tree/master/sobel/server).