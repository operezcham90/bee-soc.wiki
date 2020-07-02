# GCC

```
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc g++ gcc-5 g++-5 gcc-6 g++-6
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-6 80 --slave /usr/bin/g++ g++ /usr/bin/g++-6
```

# CMake

Download [CMake v2.8.12.1 sources](https://github.com/Kitware/CMake/releases?after=v2.8.12.1). To compile:

```
./configure
make
sudo make install
```