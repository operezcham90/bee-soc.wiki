# GCC

```
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc g++ gcc-5 g++-5 gcc-6 g++-6
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-6 80 --slave /usr/bin/g++ g++ /usr/bin/g++-6
```

# CMake

Download [CMake v3.0.0](https://github.com/Kitware/CMake/releases/tag/v3.0.0)

```
cd CMake*
./configure
make
sudo make install
```

# OpenCV

Download [OpenCV v2.4](https://github.com/opencv/opencv/tree/2.4)
```
cd opencv-2.4
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local ..
make
sudo make install
```

Find the full path to the OpenCV libraries
```
sudo find / -name "libopencv_core.so.2.4*"
```

Write the path you found to the configuration file

```
sudo nano /etc/ld.so.conf.d/opencv.conf
```

Load the configuration

```
sudo ldconfig -v
```