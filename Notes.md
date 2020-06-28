# General Notes

Using a [ZC706 board](https://www.xilinx.com/products/boards-and-kits/ek-z7-zc706-g.html). See the [Xilinx Wiki](https://xilinx-wiki.atlassian.net/wiki/spaces/A/overview) for more information.

The Honeybee Search Algorithm (HSA) has been tested in other architectures such as [CPU](https://link.springer.com/chapter/10.1007/11732242_38) and [GPU](https://www.mdpi.com/2076-3417/10/6/2122).

# Testing PS

This test used Vivado HLx 2019.1, more recent versions have replaced Xilinx SDK with Vitis.

The instructions of the tutorial video ["Building a Hardware and Software Project, Targeting the Zynq ZC702 Evaluation kit"](https://www.xilinx.com/video/fpga/building-hardware-software-zc702-evaluation-kit.html) were followed.

It is not mentioned in the video, but switch SW11 should be set to JTAG mode (00000).

The result of the Hello World template was correct. A second template was used to perform peripheral tests.

# Testing Linux

Most of the sources suggest that Linux should be cross-compiled in order to be installed on Zynq. But it is possible to use [Linux Prebuilt Images](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18842316/Linux+Prebuilt+Images), this test uses the [Zynq 2015.2 Release](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18841837/Zynq+2015.2+Release). Xilinx SDK 2017.3 was used.

An SD card was formatted using FAT32 and the following files were copied to the root folder:

* zc70x/zc706/boot.bin
* uImage
* uramdisk.image.gz
* zc70x/zc706/devicetree.dtb

SW11 was set to SD program mode (00110).

![SW11](https://i.imgur.com/8GRIOfN.png)

The SD card was inserted before powering the board.

![SD card](https://i.imgur.com/tNXQdWv.png)

Both the UART and Ethernet cables were used.

![Cables](https://i.imgur.com/sMz4g7n.png)

After powering up the board, the PC detects a new device. The SDK Terminal can be used to send and recibe text using UART.

![SDK Terminal](https://i.imgur.com/AMiS0da.png)

Once the boot sequence ends, Linux asks for user and password (root, root).

```
zynq login: root
Password: 
login[959]: root login on 'ttyPS0'
```

Commands `mkdir` and `cd` are available, but the file system is not persistent by default.

```
root@zynq:~# mkdir hola
root@zynq:~# cd hola
root@zynq:~/hola#
```

Internet access is possible using `wget` (only HTTP, HTTPS fails).

```
root@zynq:~/hola# wget http://google.com
Connecting to google.com (172.217.8.110:80)
Connecting to www.google.com (172.217.2.196:80)

index.html           100% |*******************************| 12027   0:00:00 ETA
```

The USB port was tested using an adapter and an USB flash drive. This test uses the 2017.3 Linux Release.

![USB](https://i.imgur.com/025WxXC.png)

The list of the available disks shows the partitions of the drive (sda1 and sda2).

```
root@xilinx-zc706-2017_3:~# fdisk -l

Disk /dev/mmcblk0: 7948 MB, 7948206080 bytes
255 heads, 63 sectors/track, 966 cylinders
Units = cylinders of 16065 * 512 = 8225280 bytes

        Device Boot      Start         End      Blocks  Id System
/dev/mmcblk0p1               1         967     7759872   c Win95 FAT32 (LBA)
Partition 1 has different physical/logical endings:
     phys=(965, 254, 63) logical=(966, 47, 41)

Disk /dev/sda: 30.9 GB, 30966546432 bytes
255 heads, 63 sectors/track, 3764 cylinders
Units = cylinders of 16065 * 512 = 8225280 bytes

   Device Boot      Start         End      Blocks  Id System
/dev/sda1               1        3765    30236160   7 HPFS/NTFS
/dev/sda2            3765        3765         512   e Win95 FAT16 (LBA)
```

In order to read or write, the partition should be mounted.

```
root@xilinx-zc706-2017_3:/mnt# mount /dev/sda2 /mnt
root@xilinx-zc706-2017_3:/mnt# cd /mnt
```

The `cat` command is available to print the contents of text files.

```
root@xilinx-zc706-2017_3:/mnt# cat saludo.txt
Hola ZC706root@xilinx-zc706-2017_3:/mnt#
```

Files and folders can be written.

```
root@xilinx-zc706-2017_3:/mnt# mkdir respuesta
root@xilinx-zc706-2017_3:/mnt# cd respuesta
root@xilinx-zc706-2017_3:/mnt/respuesta# echo Hola desde la ZC706 > respuesta.txt
root@xilinx-zc706-2017_3:/mnt/respuesta# cat respuesta.txt
Hola desde la ZC706
root@xilinx-zc706-2017_3:/mnt/respuesta# cd /
root@xilinx-zc706-2017_3:/# umount /mnt
```

Confirmation:

![File](https://i.imgur.com/YAQq3bW.png)

# Testing PS and PL

## Reconfigurable Hardware

A block design was made using Vivado 2017.3. It allows to output 4 bits through the GPIO LEDs in the board. The output that is received from the PS is first negated, to make sure the PL is used.

![Block Design](https://i.imgur.com/kp7Uc9M.png)

The constraints file has to define which pins are used as outputs.

```
set_property PACKAGE_PIN Y21 [get_ports led_4bits[3]]
set_property IOSTANDARD LVCMOS25 [get_ports led_4bits[3]]
set_property PACKAGE_PIN G2 [get_ports led_4bits[2]]
set_property IOSTANDARD LVCMOS15 [get_ports led_4bits[2]]
set_property PACKAGE_PIN W21 [get_ports led_4bits[1]]
set_property IOSTANDARD LVCMOS25 [get_ports led_4bits[1]]
set_property PACKAGE_PIN A17 [get_ports led_4bits[0]]
set_property IOSTANDARD LVCMOS15 [get_ports led_4bits[0]]
```

The synthesis process is started and the bitstream (.bit) is created, this file is exported to be used with Xilinx SDK.

## Operating System

### First Stage Boot Loader

Using Xilinx SDK, a new application project was created with the FSBL (First Stage Boot Loader) template. This project loads and executes a Linux kernel.

![FSBL](https://i.imgur.com/Juz4B5i.png)

### Boot Image

The left click menu option "Create Boot Image" was selected. By default, this window lists two files .bit and FSBL.elf. The developer has to add a third file called u-boot.elf. The file could be generated using cross-compilation or copied from the [prebuilt releases](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18841837/Zynq+2015.2+Release). The result is the BOOT.bin file.

![Boot Image](https://i.imgur.com/A15qriQ.png)

### Device Tree

The devicetree.dtb helps the OS to find external hardware (like the LEDs). A basic template can be generated by Xilinx SDK.

The repository [device-tree-xlnx](https://github.com/Xilinx/device-tree-xlnx) is required, either git clone or download the contents. Follow the route Window > Preferences > Repositories in Xilinx SDK and add the path to the repo.

![device-tree-xlnx](https://i.imgur.com/Xp4BuyT.png)

Then File > New > Board Support Project. Select the option device_tree and continue. The generated files have the extension .dts and have to be compiled into .dtb.

![Device Tree Source](https://i.imgur.com/TsARHux.png)

To generate the binary file, the Linux terminal is used.

```
cpp -nostdinc -I include -I arch  -undef -x assembler-with-cpp  system-top.dts system-top.dts.preprocessed
sudo apt-get install device-tree-compiler
dtc -I dts -O dtb -i . -o devicetree.dtb system-top.dts.preprocessed
```

### Root File System

An SD card is used as root file system. Two partitions are created using gparted.

![gparted](https://i.imgur.com/65R54dM.png)

The root folder structure is downloaded and written to the SD card.

```
wget http://releases.linaro.org/archive/12.12/ubuntu/vexpress/linaro-precise-ubuntu-desktop-20121124-560.tar.gz
sudo tar --strip-components=3 -C /media/ubuntu/rootfs -xzpf linaro-precise-ubuntu-desktop-20121124-560.tar.gz binary/boot/filesystem.dir
ls /media/ubuntu/rootfs/
```

![Root folders](https://i.imgur.com/MA4hhL3.png)

### Environment Configuration
The [uEnv.txt](https://github.com/operezcham90/bee-soc/blob/master/uEnv.txt) file is included to override the default boot sequence. It allows to use the SD card as root file system and prints a custom message.

### Copy Files to SD

The generated files are copied to the BOOT partition of the SD card. The uImage file could be generated using cross-compilation or copied from the [prebuilt releases](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18841837/Zynq+2015.2+Release).

![Boot partition](https://i.imgur.com/yXUocq5.png)

### Using GPIO

The following commands set two output bits as 1 (on). The output LEDs show the opossite result (off) because of the PL configuration.

```
root@linaro-ubuntu-desktop:/# echo 902 > /sys/class/gpio/export
root@linaro-ubuntu-desktop:/# echo 903 > /sys/class/gpio/export
root@linaro-ubuntu-desktop:/# echo out > /sys/class/gpio/gpio902/direction
root@linaro-ubuntu-desktop:/# echo 1 > /sys/class/gpio/gpio902/value
root@linaro-ubuntu-desktop:/# echo out > /sys/class/gpio/gpio903/direction
root@linaro-ubuntu-desktop:/# echo 1 > /sys/class/gpio/gpio903/value
```

The output is "1100", or the negation of "0011".

![Output LEDs](https://i.imgur.com/nWop0fg.png)

# Other

## Telnet

Make sure the board has Internet access to use Telnet. Follow the instructions of ["Installation & Configuration of Telnet Server || Ubuntu/Debian"](https://www.youtube.com/watch?v=wf5EQM4FCZU). To enable root login follow the instructions of [this forum post](https://www.unix.com/linux/42697-how-enable-telnet-root-user.html).

## Allow HTTPS

```
ntpdate 129.6.15.28
sudo update-ca-certificates
```

## NodeJS

Use the following commands to install and verify.

```
apt-get install nodejs
reboot
node -v
apt-get install npm
npm config set registry http://registry.npmjs.org/
npm -v
```

### OpenCV.js

See the [examples](https://docs.opencv.org/master/dc/de6/tutorial_js_nodejs.html). Download:

```
wget https://docs.opencv.org/master/opencv.js
wget https://docs.opencv.org/master/utils.js
```

### v0.11.9

First install the essential build tools. Then use the following commands:

```
wget http://nodejs.org/dist/v0.11.9/node-v0.11.9.tar.gz
tar -zxvf node-v0.11.9.tar.gz
cd node-v0.11.9
./configure --without-snapshot --dest-cpu=arm --dest-os=linux
make
sudo make install
```

### v0.11.13

This version adds native promise support. Same steps as v0.11.9 but follow the instructions of https://github.com/nodejs/node-v0.x-archive/issues/8161 before make.

## Write to Physical Memory

Install busybox devmem.

```
sudo apt-get install busybox
```

Read and write commands.

```
sudo busybox devmem 0x12345678
sudo busybox devmem 0x12345678 w 0x9abcdef0
```

## Enable USB

Download the [Zynq Linux 2016.1 Release](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18842531/Zynq+2016.1+Release).

Replace the 2015.2 devicetree and uImage with the 2016.1 files, but keep the 2015.2 u-boot.elf.

AXI GPIO drivers will be disabled but busybox read and write commands can be used without problem.

## Build Tools

Default version:

```
sudo apt-get update
sudo apt-get install build-essential
```

Update version [[source](https://tuxamito.com/wiki/index.php/Installing_newer_GCC_versions_in_Ubuntu)]

```
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc g++ gcc-5 g++-5 gcc-6 g++-6
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-6 80 --slave /usr/bin/g++ g++ /usr/bin/g++-6
```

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

### CMake

```
git clone --branch v2.8.12.2 https://github.com/Kitware/CMake.git
cd CMake
./configure
make
sudo make install
reboot
cmake --version
```

### OpenCV

```
git clone --branch 2.4 https://github.com/opencv/opencv.git
```