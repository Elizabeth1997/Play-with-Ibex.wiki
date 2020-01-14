`pip install metis`
however you cannot import metis cause METIS itself is not included with this wrapper
you can install metic properly by following the official [installation instruction](https://metis.readthedocs.io/en/latest/) 
[METIS (official website)](http://glaros.dtc.umn.edu/gkhome/metis/metis/overview)
1) `Download metis-5.1.0.tar.gz` from [metic download](http://glaros.dtc.umn.edu/gkhome/metis/metis/download) and unpack it

unpack

`gunzip metis-5.1.0.tar.gz`

`tar -xvf metis-5.1.0.tar`

2) `cd metis-5.1.0` # enter the directory

3) `make config shared=1 prefix=~/.local/ `

when I ran this command, there was an error that is _**cmake: command not found**_

Building METIS requires CMake 2.8, found at http://www.cmake.org/, as well as GNU make.

make exists and you can check the version by

`make --version`

how to install cmake

download in ~ directory [Cmake](https://cmake.org/download/)

[Cmake installation on CentOS 7 instruction](https://gist.github.com/1duo/38af1abd68a2c7fe5087532ab968574e)

`cd cmake-3.*`

`./bootstrap --prefix=/usr/local` # in my case, this command should be ./bootstrap --prefix=~/.local

`make -j$(nproc)`

`make install`

`/home/xiongc/.local/bin/cmake --version ` # check the version of cmake

however I cannot directly use cmake command, I can only use /home/xiongc/.local/bin/cmake
So the error is not solved.

`rm -rf build/Linux-x86_64
mkdir -p build/Linux-x86_64
cd build/Linux-x86_64 && cmake /home/xiongc/metis-5.1.0 -DCMAKE_VERBOSE_MAKEFILE=1 -DGKLIB_PATH=/home/xiongc/metis-5.1.0/GKlib -DCMAKE_INSTALL_PREFIX=/home/xiongc/.local/ -DSHARED=1 -DCMAKE_C_COMPILER=gcc-6.4
/bin/sh: cmake: command not found`

So I run the commands by myself:

`cd ~/metis-5.1.0/build`

`mkdir Linux-x86_64`

`cd Linux-x86_64`

`/home/xiongc/.local/bin/cmake /home/xiongc/metis-5.1.0 -DCMAKE_VERBOSE_MAKEFILE=1 -DGKLIB_PATH=/home/xiongc/metis-5.1.0/GKlib -DCMAKE_INSTALL_PREFIX=/home/xiongc/.local/ -DSHARED=1`

then succeed! 

`cd ~/metis-5.1.0/`

4) `make install`
5) `export METIS_DLL=~/.local/lib/libmetis.so` # in my case `export METIS_DLL=/home/xiongc/.local/lib/libmetis.so` I should use the whole full path instead of ~

However, if I run the python script on my local Pycharm using SSH remote interpreter, I have to add these two lines of code in the beginning 

`import os`

`os.environ['METIS_DLL'] = '/home/xiongc/.local/lib/libmetis.so'`

Finish!
Try with importing metis!

install networkx

In networkx-2.4 version, the Graph object doesn't have node attribute. 

Error

`AttributeError: 'Graph' object has no attribute 'node'`

Thus, install networkx-2.3 by

`pip install networkx==2.3`