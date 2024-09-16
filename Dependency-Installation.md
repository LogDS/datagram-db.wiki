# Getting Started

## Linux

### Installing GCC-13 and G++-13

You can first try whether you can install this via package manager:

```bash
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt update
sudo apt install --reinstall gcc-13 g++-13 g++-13-multilib gcc-13-multilib
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 131 --slave /usr/bin/g++ g++ /usr/bin/g++-13 --slave /usr/bin/gcov gcov /usr/bin/gcov-13
```

If your system does not provide [GCC-13](https://gcc.gnu.org/gcc-13/) or any later version, then you can install it via [this](https://github.com/datagram-db/datagram-db/blob/v3.0/scripts/build-gcc.sh) script. This process might take some time.

### Installing CMake 3.30

For installing [CMake 3.30](https://cmake.org/cmake/help/latest/release/3.30.html), 

```bash
sudo apt remove --purge --auto-remove cmake
sudo apt update && \
sudo apt install -y software-properties-common lsb-release && \
sudo apt clean all
sudo apt update
sudo apt-get install libssl-dev
wget https://github.com/Kitware/CMake/releases/download/v3.30.3/cmake-3.30.3.tar.gz
tar -xf cmake-3.30.3.tar.gz
cd cmake-3.30.3
./bootstrap --parallel=$(nrpoc --all)
make -j $(nrpoc --all)
sudo make install && cd .. && rm -rf cmake-3.30.3
```

### Installing Python3.10

Please observe that Python 3.8 is not currently supported by the python wrapper, as it is using a package manager for installing the project via ```pyproject.toml``` rather than the traditional setup.py script (which will be discontinued in any later Python version). If your system does not provide dependencies for [Python3.10](https://www.python.org/downloads/release/python-31015/), you can install python3.10 via deadsnakes [as follows](https://gist.github.com/rutcreate/c0041e842f858ceb455b748809763ddb):

```bash
sudo apt update
sudo apt install software-properties-common -y
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.10 python3.10-venv python3.10-dev
curl -sS https://bootstrap.pypa.io/get-pip.py | python3.10
```