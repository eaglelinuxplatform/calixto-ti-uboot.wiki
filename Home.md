## **Host System Requirements** ##

   Host machine running a GNU/Linux OS preferably Ubuntu 18.04 

   >Please ensure you have git installed in your host machine

    $ sudo apt-get install git

> Download Cross Compiler Toolchain

```
$ cd /opt
$ wget https://bitbucket.org/calixtolinuxplatform/calixto-buildroot/downloads/gcc-linaro-arm-linux-gnueabihf-4.9-2014.09_linux.tar.xz
$ tar -xvf gcc-linaro-arm-linux-gnueabihf-4.9-2014.09_linux.tar.xz

```

> Clone the U-boot Source Repository

```
$ git clone https://github.com/eaglelinuxplatform/calixto-ti-uboot.git
$ cd calixto-ti-uboot

```
> Checkout required branch

```
$ git checkout 2013.10    ---> For 2013.10 branch

```

## **Compiling the U-boot** ##

> Setting Up ToolChain for Building U-boot

```
$ export PATH=/opt/gcc-linaro-arm-linux-gnueabihf-4.9-2014.09_linux/bin:$PATH
$ export ARCH=arm
$ export CROSS_COMPILE=arm-linux-gnueabihf-

```

>Setting up the U-boot configuration for first time

```
Refer boards.cfg file and select Target config file

$ make distclean
$ make am335x_calixto_nxt_ddr512_config           // config file for am335x-versa-nxt som with 512MB DDR
```

>Compiling U-boot Source

```

$ make

```