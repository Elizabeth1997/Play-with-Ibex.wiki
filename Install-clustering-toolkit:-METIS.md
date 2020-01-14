`pip install metis`
however you cannot import metis cause METIS itself is not included with this wrapper
you can install metic properly by following the official [installation instruction](https://metis.readthedocs.io/en/latest/) 
[METIS (official website)](http://glaros.dtc.umn.edu/gkhome/metis/metis/overview)
1) `Download metis-5.1.0.tar.gz` from [metic download](http://glaros.dtc.umn.edu/gkhome/metis/metis/download) and unpack it

unpack

`gunzip metis-5.1.0.tar.gz`

`tar -xvf metis-5.1.0.tar`

2) cd metis-5.1.0 # enter the directory

3) make config shared=1 prefix=~/.local/ 
<br>
when I ran this command, there was an error that is _**cmake: command not found**_
<br>
Building METIS requires CMake 2.8, found at http://www.cmake.org/, as well as GNU make.
<br>
make exists and you can check the version by
<br>
`make --version`
<br>
how to install cmake
<br>
download in ~ directory [Cmake](https://cmake.org/download/)
<br>
[Cmake installation on CentOS 7 instruction](https://gist.github.com/1duo/38af1abd68a2c7fe5087532ab968574e)
<br>
`cd cmake-3.*`
<br>
`./bootstrap --prefix=/usr/local` # in my case, this command should be ./bootstrap --prefix=~/.local
<br>
`_make -j$(nproc)_`
<br>
`make install`
<br>
`/home/xiongc/.local/bin/cmake --version ` # check the version of cmake
<br>
however I cannot directly use cmake command, I can only use /home/xiongc/.local/bin/cmake
So the error is not solved.
<br>
`rm -rf build/Linux-x86_64
mkdir -p build/Linux-x86_64
cd build/Linux-x86_64 && cmake /home/xiongc/metis-5.1.0 -DCMAKE_VERBOSE_MAKEFILE=1 -DGKLIB_PATH=/home/xiongc/metis-5.1.0/GKlib -DCMAKE_INSTALL_PREFIX=/home/xiongc/.local/ -DSHARED=1 -DCMAKE_C_COMPILER=gcc-6.4
/bin/sh: cmake: command not found`

So I run the commands by myself:
cd ~/metis-5.1.0/build
mkdir Linux-x86_64
cd Linux-x86_64
/home/xiongc/.local/bin/cmake /home/xiongc/metis-5.1.0 -DCMAKE_VERBOSE_MAKEFILE=1 -DGKLIB_PATH=/home/xiongc/metis-5.1.0/GKlib -DCMAKE_INSTALL_PREFIX=/home/xiongc/.local/ -DSHARED=1
# then succeed! 
cd cd ~/metis-5.1.0/
4) make install
5) export METIS_DLL=~/.local/lib/libmetis.so
Finish!
Try with importing metis!