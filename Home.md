# Evaluation Board

The [ZC706 board](https://www.xilinx.com/products/boards-and-kits/ek-z7-zc706-g.html) has a [Zynq-7000 SoC](https://www.xilinx.com/products/silicon-devices/soc/zynq-7000.html). The Processing System (PS) has two [ARM A9](https://developer.arm.com/ip-products/processors/cortex-a/cortex-a9) CPUs and the Programmable Logic (PL) has the properties of an [Artix-7](https://www.xilinx.com/products/silicon-devices/fpga/artix-7.html) FPGA.

# Reconfigurable Hardware

The design uses [AXI GPIO](https://www.xilinx.com/support/documentation/ip_documentation/axi_gpio/v2_0/pg144-axi-gpio.pdf) to allow communication between PS and PL. [Vivado HLx 2017.3](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vivado-design-tools/archive.html) was used.

8 integers (32 bit) are received as input, the [Sobel operator](https://en.wikipedia.org/wiki/Sobel_operator) is computed and returned as a single integer.

The 8 input integers have to be written into the following physical memory addresses:

```
0x41200000
0x41210000
0x41220000
0x41230000
0x41240000
0x41250000
0x41260000
0x41270000
```

The result is read from `0x41280000`.

Custom VHDL modules are used to compute [convolution](https://github.com/operezcham90/bee-soc/blob/master/gradient.vhd) and [sum of squares](https://github.com/operezcham90/bee-soc/blob/master/sobel.vhd), but the square root is performed using the [CORDIC IP Core](https://www.xilinx.com/support/documentation/ip_documentation/cordic/v6_0/pg105-cordic.pdf). Since the square root is obtained sequentially, an output signal is used to start the operation (`0x41290000`) and an input signal is used to check if the operation is over (`0x412A0000`).

Block design [[See full image](https://i.imgur.com/qHhd6nq.png)]
![Block Design](https://i.imgur.com/qHhd6nq.png)

# Operating System

Linux can be installed in the PS. It is common to [build Linux](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18841996/Linux) for Zynq-7000 projects. But, this project is based on [Linux prebuilt images](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18842316/Linux+Prebuilt+Images). Two versions were used:

* [Zynq 2015.2 Release](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18841837/Zynq+2015.2+Release)
* [Zynq 2016.1 Release](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18842531/Zynq+2016.1+Release)

The following files are used:

* [u-boot.elf](https://github.com/operezcham90/bee-soc/blob/master/u-boot.elf) (2015.2). This file is compatible with our [uEnv.txt](https://github.com/operezcham90/bee-soc/blob/master/uEnv.txt) that forces the Linux kernel to use a physical root file system.
* [devicetree.dtb](https://github.com/operezcham90/bee-soc/blob/master/devicetree.dtb) (2016.1). This file describes the external connections of the board such as the USB port.
* [uImage](https://github.com/operezcham90/bee-soc/blob/master/uImage) (2016.1). This file has the correct drivers to use the hardware that is described by the devicetree.

# Software Upgrade

Upgrade GCC.

```
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc g++ gcc-5 g++-5 gcc-6 g++-6
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-6 80 --slave /usr/bin/g++ g++ /usr/bin/g++-6
```

Install Git.

```
sudo apt-get install git
```

Download and build CMake (currently v3.16.8).

```
git clone https://github.com/Kitware/CMake.git
cd CMake
./configure
make
sudo make install
reboot
cmake --version
```

Download and build OpenCV 2.4

```
git clone --branch 2.4 https://github.com/opencv/opencv.git
cd opencv
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local ..
make
sudo make install
sudo find / -name "libopencv_core.so.*"
sudo gedit /etc/ld.so.conf.d/opencv.conf
```

Add the path to the `/build/lib/` folder. Finally use `sudo ldconfig -v | grep opencv`.