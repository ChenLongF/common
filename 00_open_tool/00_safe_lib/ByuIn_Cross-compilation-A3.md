# A3平台交叉编译

## zlib-1.3.1 交叉编译步骤

### 1. 配置环境变量和参数

在进行交叉编译之前，需要设置相应的环境变量和配置参数。以下是具体的配置命令：

```bash
tar -zxvf zlib-1.3.1.tar.gz
cd zlib-1.3.1
export CROSS_SYSROOT=/opt/sysroots/cortexa72-cortexa53-xilinx-linux
export CC=/opt/gnu/aarch64/lin/aarch64-linux/bin/aarch64-linux-gnu-gcc
export CFLAGS="--sysroot=/opt/sysroots/cortexa72-cortexa53-xilinx-linux"
 ./configure --prefix=/drgfly/lib/zlib --enable-shared 

make
make install
```

其中，`CROSS_SYSROOT` 变量指定交叉编译的系统根目录，`CROSS_COMPILE` 变量指定交叉编译工具链的路径，`configure` 命令用于配置 zlib 编译参数。


## OpenSSL-3.5.0 交叉编译步骤

### 1. 配置环境变量和参数

在进行交叉编译之前，需要设置相应的环境变量和配置参数。以下是具体的配置命令：

```bash
tar -zxvf openssl-3.5.0.tar.gz
cd openssl-3.5.0
CROSS_SYSROOT=/opt/sysroots/cortexa72-cortexa53-xilinx-linux \
./Configure linux-elf no-asm zlib zlib-dynamic shared \
--prefix=/drgfly/lib/openssl \
--with-zlib-include=/drgfly/lib/zlib/include \
--with-zlib-lib=/drgfly/lib/zlib/lib \

make
make install
```
其中
CROSS_SYSROOT：指定目标系统的根目录。\
CROSS_COMPILE：指定交叉编译器的路径。\
./Configure：运行 OpenSSL 的配置脚本。\
linux-elf：指定目标平台类型。\
no-asm：禁用汇编优化。\
zlib zlib-dynamic shared：启用动态链接的 zlib 支持，并生成共享库。（开启后就有依赖关系）\
--prefix：指定安装目录。\
--with-zlib-include 和 --with-zlib-lib：指定 zlib 的头文件和库文件路径。\
--cross-compile-prefix：指定交叉编译工具链的前缀。\
### 注意事项
当编译时要链接Zlib时，在make过程中会报错，通过看编译错误提示，时因为编译器找不到，路径重复导致，删除CROSS_COMPILE和--cross-compile-prefix后就make成功了。



##  libssh-0.11.1.tar.xz交叉编译步骤

### 1. 配置环境变量和参数

在进行交叉编译之前，需要设置相应的环境变量和配置参数。以下是具体的配置命令：

```bash
方法1：
tar -zxvf libssh-0.11.1.tar.xz
cd libssh-0.11.1
export CROSS_SYSROOT=/opt/sysroots/cortexa72-cortexa53-xilinx-linux
export CC=/opt/gnu/aarch64/lin/aarch64-linux/bin/aarch64-linux-gnu-gcc
export CFLAGS="--sysroot=/opt/sysroots/cortexa72-cortexa53-xilinx-linux"
./configure --prefix=/drgfly/lib/libssh --with-openssl=/drgfly/lib/openssl --with-zlib=/drgfly/lib/zlib --disable-shared

make
make install
```
```bash
方法2：
tar -zxvf libssh-0.11.1.tar.xz
cd libssh-0.11.1
mkdir build
cd build

cmake \
-DOPENSSL_ROOT_DIR=/drgfly/lib/openssl \
-DOPENSSL_CRYPTO_LIBRARY=/drgfly/lib/openssl/lib/libcrypto.so \
-DUNIT_TESTING=OFF \
-DCMAKE_TOOLCHAIN_FILE=/BuyIn_Project/toolchain.cmake \
-DCMAKE_INSTALL_PREFIX=/drgfly/lib/libssh \
-DCMAKE_BUILD_TYPE=Release \
-DBUILD_STATIC_LIB=ON \
-DBUILD_SHARED_LIBS=ON \
-DWITH_GCRYPT=OFF \
-DWITH_MBEDTLS=OFF \
-DWITH_ZLIB=ON \
-DZLIB_INCLUDE_DIR=/drgfly/lib/zlib/include \
-DZLIB_LIBRARY="/drgfly/lib/zlib/lib/libz.so.1" \
..

make
make insatll
```
其中，`CROSS_SYSROOT` 变量指定交叉编译的系统根目录，`CROSS_COMPILE` 变量指定交叉编译工具链的路径，`configure` 命令用于配置 libssh 编译参数。
### 注意事项
在方法2中需要添加toolchain.cmake文件，内容如下：
```bash
set(CMAKE_SYSTEM_NAME Linux)

set(CMAKE_SYSTEM_PROCESSOR aarch64)

set(CMAKE_C_COMPILER /opt/gnu/aarch64/lin/aarch64-linux/bin/aarch64-linux-gnu-gcc)
set(CMAKE_CXX_COMPILER /opt/gnu/aarch64/lin/aarch64-linux/bin/aarch64-linux-gnu-g++)

set(CMAKE_SYSROOT /opt/sysroots/cortexa72-cortexa53-xilinx-linux)

set(CMAKE_FIND_ROOT_PATH ${CMAKE_SYSROOT})
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)

set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} --sysroot=${CMAKE_SYSROOT}")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} --sysroot=${CMAKE_SYSROOT}")

# set(CMAKE_CROSSCOMPILING_EMULATOR /usr/bin/qemu-aarch64)

set(CMAKE_CROSSCOMPILING TRUE)

# set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)
```


##  Libssh2-1.11.1交叉编译步骤

```bash
tar -zxvf libssh2-1.11.1.tar.gz

cd libssh2-1.11.1

CFLAGS="--sysroot=/opt/sysroots/cortexa72-cortexa53-xilinx-linux" 
LDFLAGS="-L/drgfly/lib/openssl/lib" 
LIBS="-ldl -lssl -lcrypto" 
./configure \
--prefix=/drgfly/lib/libssh2 \
CFLAGS="--sysroot=/opt/sysroots/cortexa72-cortexa53-xilinx-linux" \
CC=aarch64-linux-gnu-gcc \
--host=aarch64-linux-gnu \
--with-openssl \
--with-libssl-prefix=/drgfly/lib/openssl/lib \
--with-libz \
--with-libz-prefix=/drgfly/lib/zlib/lib
```


##  curl 8.13.0交叉编译步骤

###  注意事项
libcurl依赖libpsl库，需要先编译libpsl，然后才能编译libcurl。 \
LIBPSL（Public Suffix List Library）是一个用于处理 Public Suffix List（公共后缀列表）的库。它的主要作用是帮助应用程序正确解析和管理域名中的公共后缀;
###  交叉编译libpsl
```bash
export CC=aarch64-linux-gnu-gcc \
export CXX=aarch64-linux-gnu-g++ \
./configure \
--host=aarch64-linux-gnu \
--prefix=/drgfly/lib/libpsl \
--with-sysroot=/opt/sysroots/cortexa72-cortexa53-xilinx-linux \
--enable-static \
--enable-shared

```
###  交叉编译curl
```bash

export CC=aarch64-linux-gnu-gcc \
./configure --host=aarch64-linux-gnu \
--with-sysroot=/opt/sysroots/cortexa72-cortexa53-xilinx-linux \
--host=aarch64-linux-gnu \
--with-openssl=/drgfly/lib/openssl \
--with-zlib=/drgfly/lib/zlib \
--with-libssh2=/drgfly/lib/libssh2 \
--with-libssh=/drgfly/lib/libssh \
--with-libpsl=/drgfly/lib/libpsl  \
--enable-http \
--enable-https \
--enable-ftp \
--prefix=/drgfly/lib/curl \
--enable-static \
--enable-shared

make
make install

```

##  PAM-1.7.0交叉编译步骤

PAM（Pluggable Authentication Modules）是一个用于实现认证和授权功能的模块化框架。它允许应用程序使用动态链接库（DLL）或共享对象（SO）来扩展认证和授权功能。\
该库依赖libaudit,Libselinux-3.7(依赖Libsepol-3.7)；

### 交叉编译libaudit
```bash
export CC=aarch64-linux-gnu-gcc 
export CXX=aarch64-linux-gnu-g++ 
export AR=aarch64-linux-gnu-ar 
export LD=aarch64-linux-gnu-ld 
export RANLIB=aarch64-linux-gnu-ranlib 
export NM=aarch64-linux-gnu-nm

./autogen.sh

./configure \
--host=aarch64-linux-gnu \
--with-python3=no \
--enable-gssapi-krb5=no \
--with-arm \
--with-aarch64 \
--with-libcap-ng=no \
--disable-zos-remote \
--with-sysroot=/opt/sysroots/cortexa72-cortexa53-xilinx-linux \
--prefix=//drgfly/lib/audit

make
make install
```
#### 错误处理
make过程中出现错误, 解决：执行 cp ./lib/.lib/libaudit.so.1 /opt/sysroots/cortexa72-cortexa53-xilinx-linux/lib/
![alt text](image.png)

### 交叉编译Libsepol-3.7
```bash
export CC=aarch64-linux-gnu-gcc
export CXX=aarch64-linux-gnu-g++
export AR=aarch64-linux-gnu-ar
export RANLIB=aarch64-linux-gnu-ranlib
make
make install DESTDIR=/drgfly/lib/libsepol
```

### 交叉编译Libselinux-3.7
```bash
export CC=aarch64-linux-gnu-gcc
export CXX=aarch64-linux-gnu-g++
export AR=aarch64-linux-gnu-ar
export RANLIB=aarch64-linux-gnu-ranlib
export SYSROOT=/opt/sysroots/cortexa72-cortexa53-xilinx-linux
export CFLAGS="-I/drgfly/lib/libsepol/usr/include -I/opt/sysroots/cortexa72-cortexa53-xilinx-linux/usr/include" 
export LDFLAGS="--sysroot=/opt/sysroots/cortexa72-cortexa53-xilinx-linux -L/drgfly/lib/libsepol/lib -L/drgfly/lib/libsepol/usr/lib -L/opt/sysroots/cortexa72-cortexa53-xilinx-linux/usr/lib/ -L/opt/sysroots/cortexa72-cortexa53-xilinx-linux"

make
make DESTDIR=/drgfly/lib/libselinux install
```

### 交叉编译LibPAM-1.7.0
```bash
1，安装前需要到源码中ci目录下找到install-dependencies.sh,执行后将安装依赖包
2，使用meson构建，确保meson版本>0.62.0
3，新建cross-file.txt配置交叉编译前缀
4,执行以下命令
export QEMU_LD_PREFIX=/opt/sysroots/cortexa72-cortexa53-xilinx-linux
 meson setup builddir --cross-file /BuyIn_Project/cross-file.ini
 meson compile -C builddir
 meson install -C builddir --destdir /drgfly/lib/pam



```

### 注意事项
在编译时，可以新增cross-file.ini文件，添加如下内容：
```bash
[binaries]
c = 'aarch64-linux-gnu-gcc'
cpp = 'aarch64-linux-gnu-g++'
ar = 'aarch64-linux-gnu-ar'
strip = 'aarch64-linux-gnu-strip'
pkgconfig = 'pkg-config'

[properties]
sys_root = '/opt/sysroots/cortexa72-cortexa53-xilinx-linux'
pkg_config_libdir = '/opt/sysroots/cortexa72-cortexa53-xilinx-linux/usr/lib/pkgconfig:/opt/sysroots/cortexa72-cortexa53-xilinx-linux/usr/share/pkgconfig'
c_args = ['-I/drgfly/lib/libselinux/usr/include', '-I/drgfly/lib/audit/include','-I/opt/sysroots/cortexa72-cortexa53-xilinx-linux/usr/include']
c_link_args = ['-L/drgfly/lib/libselinux/lib', '-L/drgfly/lib/libselinux/usr/lib', '-L/drgfly/lib/audit/lib', '-Wl,-rpath-link,/drgfly/lib/audit/lib']
prefix = '/drgfly/lib/pam'
securedir = '/drgfly/lib/pam/security'

[host_machine]
system = 'linux'
cpu_family = 'aarch64'
cpu = 'aarch64'
endian = 'little'
```
如果出现指定库路径找不到，就在配置文件中使用rpath-link参数指定库路径；或者修改meson.build文件中添加如下内容：
```bash
meson.build中的内容；
libaudit = dependency('audit', required: false)
  # 尝试手动查找 libaudit
  libaudit = cc.find_library('audit',
    dirs: '/drgfly/lib/audit/lib',
    required: get_option('audit')
  )
  # 手动添加头文件路径
  audit_inc = include_directories('/drgfly/lib/audit/include')


# 手动指定 libcrypt 库路径
libcrypt = cc.find_library('crypt',
  dirs: '/opt/sysroots/cortexa72-cortexa53-xilinx-linux/usr/lib',  # 替换为实际的 libcrypt 库路径
  required: false
)

# 手动指定 libcrypt 头文件路径
crypt_inc = include_directories('/opt/sysroots/cortexa72-cortexa53-xilinx-linux/usr/include')  # 替换为实际的 libcrypt 头文件路径

# 检查 crypt_r 函数是否存在
crypt_h = cdata.get('HAVE_CRYPT_H') == 1 ? '''#include <crypt.h>''' : '''#include <unistd.h>'''
foreach f: ['crypt_r']
  if cc.has_function(f, prefix: crypt_h,
                     args: '-D_GNU_SOURCE',
                     dependencies: libcrypt,
                     include_directories: crypt_inc)
    cdata.set('HAVE_' + f.to_upper(), 1)
  endif
endforeach

# 手动指定 libselinux 库路径
libselinux = cc.find_library('selinux',
  dirs: '/drgfly/lib/libselinux/lib',  # 替换为实际的 libselinux 库路径
  required: get_option('selinux')
)

# 手动指定 libselinux 头文件路径
selinux_inc = include_directories('/drgfly/lib/libselinux/include')  # 替换为实际的 libselinux 头文件路径

# 检查 libselinux 相关函数是否存在
if libselinux.found()
  cdata.set('WITH_SELINUX', 1)
  foreach f: ['getseuser', 'setkeycreatecon']
    if cc.has_function(f, prefix: '#include <selinux/selinux.h>',
                       dependencies: libselinux,
                       include_directories: selinux_inc)
      cdata.set('HAVE_' + f.to_upper(), 1)
    endif
  endforeach
endif
```

##  Openssh 10.0.p1交叉编译步骤

Openssh 依赖pcre2库，需要先编译pcre2，然后才能编译Openssh。 \
### 交叉编译pcre2-10.45
```bash
CXX=aarch64-linux-gnu-g++ CC=aarch64-linux-gnu-gcc
 ./configure \
 --prefix=/drgfly/lib/pcre2 \
 --host=aarch64-linux-gnu \
 --disable-ebcdic \
 --enable-unicode \
 --with-sysroot=/opt/sysroots/cortexa72-cortexa53-xilinx-linux
make
make install
```

### 交叉编译Openssh-10.0.p1
```bash
export CC=aarch64-linux-gnu-gcc 
export CXX=aarch64-linux-gnu-g++ 
export AR=aarch64-linux-gnu-ar 
export LD=aarch64-linux-gnu-ld 
export RANLIB=aarch64-linux-gnu-ranlib 
export NM=aarch64-linux-gnu-nm
export CPPFLAGS=" \
--sysroot=/opt/sysroots/cortexa72-cortexa53-xilinx-linux \
-I/drgfly/lib/pam/usr/include \
-I/drgfly/lib/libselinux/usr/include \
-I/drgfly/lib/pcre2/include \
-I/drgfly/lib/audit/include \
-I/drgfly/lib/zlib/include \
-I/drgfly/lib/openssl/include" 

export LDFLAGS="\
-L/drgfly/lib/pam/usr/lib \
-L/drgfly/lib/libselinux/usr/lib \
-L/drgfly/lib/libselinux/lib \
-L/opt/sysroots/cortexa72-cortexa53-xilinx-linux/usr/lib/lib_bakup \
-L/opt/sysroots/cortexa72-cortexa53-xilinx-linux/lib \
-L/drgfly/lib/zlib/lib \
-L/drgfly/lib/openssl/lib \
-Wl,-rpath-link,/drgfly/lib/openssl/lib \
-L/drgfly/lib/audit/lib \
-L/drgfly/lib/pcre2/lib -lpcre2-8" 

./configure \
--host=aarch64-linux-gnu \
 --with-zlib=/drgfly/lib/zlib \
--with-audit=linux \
--with-pam \
--with-selinux  \
--with-ssl-dir=/drgfly/lib/openssl \
--with-cppflags=" \
--sysroot=/opt/sysroots/cortexa72-cortexa53-xilinx-linux \
-I/drgfly/lib/pam/usr/include \
-I/drgfly/lib/libselinux/usr/include \
-I/drgfly/lib/pcre2/include \
-I/drgfly/lib/audit/include \
-I/drgfly/lib/openssl/include" \
--with-ldflags="\
-L/drgfly/lib/pam/usr/lib \
-L/drgfly/lib/libselinux/usr/lib \
-L/drgfly/lib/libselinux/lib \
-L/opt/sysroots/cortexa72-cortexa53-xilinx-linux/usr/lib/lib_bakup \
-L/opt/sysroots/cortexa72-cortexa53-xilinx-linux/lib \
-L/drgfly/lib/openssl/lib \
-L/drgfly/lib/audit/lib \
-L/drgfly/lib/pcre2/lib" \
--with-ldflags-after="\
-L/drgfly/lib/pam/usr/lib \
-L/drgfly/lib/libselinux/usr/lib \
-L/drgfly/lib/libselinux/lib \
-L/opt/sysroots/cortexa72-cortexa53-xilinx-linux/usr/lib/lib_bakup \
-L/opt/sysroots/cortexa72-cortexa53-xilinx-linux/lib \
-L/drgfly/lib/openssl/lib \
-L/drgfly/lib/audit/lib \
-L/drgfly/lib/pcre2/lib" \
--with-libs="-lpthread -lpcre2-8 -lselinux" \
--prefix=/drgfly/lib/openssh

make

make install
```
在执行make install时，可能会报如下错误：\
存在问题1:
```bash
/usr/bin/install -c -m 0755 -s ssh /drgfly/lib/openssh/bin/ssh strip: Unable to recognise the format of the input file `/drgfly/lib/openssh/bin/ssh' /usr/bin/install: strip process terminated abnormally 
make: *** [Makefile:438: install-files] Error 1
```
错误提示strip工具无法处理ssh,原因是makefile里面用install工具调用的strip工具，不是目标平台的，所以通过更改makefile里面的STRIP_OPTION变量解决，即将‘-s’改为‘STRIP_OPT=-s --strip-program=aarch64-linux-gnu-strip’

问题2：安装时qemu-aarch64: Could not open '/lib/ld-linux-aarch64.so.1': No such file or directory make: *** [Makefile:492: host-key] Error 255
将交叉编译工具链中的库，拷贝到/lib下；\
问题3：Privilege separation user sshd does not exist
创建sshd用户；sudo useradd -r -M -s /usr/sbin/nologin sshd

### 交叉编译libxml2-2.14.3
```bash
export CC=arm-linux-gnueabihf-gcc 
export LDFLAGS="-L/drgfly/lib/zlib/lib"
export CPPFLAGS="-I/drgfly/lib/zlib/include"
./configure \
--prefix=/drgfly/lib/libxml2 \
--host=arm-linux-gnueabihf \
 --enable-static=yes \
 --with-python=no

make 
make install
```

##  总结
在交叉编译过程中不同的库会添加不同的临时环境变量，这些变量可能会对其他库编译时造成影响，因此可以使用printenv查看当前设置了那些环境变量，可以使用unset命令清除掉；同时呢遇到问题时多排查一些错误日志输出，例如config.log,CMakeError.log等；
