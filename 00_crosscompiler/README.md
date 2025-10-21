AArch64 交叉编译器
==================

在开始本教程之前，你需要一些工具。主要是一套用于 AArch64 架构的编译器以及其配套工具。

重要提示：本文档并不是讲如何通用地构建交叉编译器，而是专门说明如何为 *aarch64-elf* 目标构建交叉编译器。
如果遇到问题，请搜索“如何构建 gcc 交叉编译器”或在相关操作系统的支持论坛上提问。我无法也不会为你的主机环境提供调试支持，
这些问题需要你自行解决。正如介绍中所述，我假定你已经知道如何编译程序（包括编译交叉编译器）。

每个示例目录都有两个 Makefile：一个用于 GNU gcc，另一个用于 LLVM clang。请选择你喜欢的那个。我本可以使用 makefile 变量和通用配置，
但我希望每个教程都是自包含的且无外部依赖。

LLVM 编译器与链接器
---------------------

Clang 从设计上就支持交叉编译，所以不需要像 gcc 那样为交叉编译特殊构建版本。但需要注意的是，clang 对应的链接器使用略有不同的目标名称（没有中划线），请留意。

```sh
clang --target=aarch64-elf
ld.lld -m aarch64elf
```

另外你还需要一些其他工具，例如可以在此处找到的 [llvm-objcopy](https://github.com/llvm-mirror/llvm/tree/master/tools/llvm-objcopy)。

构建系统
--------

我们将使用 GNU make 来组织编译。这个 make 本身不需要交叉编译，因为它只在主机上运行，而不是在目标机器上。之所以选用 GNU make，部分原因是它也是用来编译 GNU 编译器所必须的工具。

下载并解压源码
-----------------

首先，下载 binutils 和 gcc 的源码。在本示例中我使用的是写作时的较新版本。建议你检查镜像并根据需要调整文件名。

```sh
wget https://ftpmirror.gnu.org/binutils/binutils-2.30.tar.gz
wget https://ftpmirror.gnu.org/gcc/gcc-8.1.0/gcc-8.1.0.tar.gz
wget https://ftpmirror.gnu.org/mpfr/mpfr-4.0.1.tar.gz
wget https://ftpmirror.gnu.org/gmp/gmp-6.1.2.tar.bz2
wget https://ftpmirror.gnu.org/mpc/mpc-1.1.0.tar.gz
wget https://gcc.gnu.org/pub/gcc/infrastructure/isl-0.18.tar.bz2
wget https://gcc.gnu.org/pub/gcc/infrastructure/cloog-0.18.1.tar.gz
```

如果你想校验下载文件，也可以同时下载校验和与签名：

```sh
wget https://ftpmirror.gnu.org/binutils/binutils-2.30.tar.gz.sig
wget https://ftpmirror.gnu.org/gcc/gcc-8.1.0/gcc-8.1.0.tar.gz.sig
wget https://ftpmirror.gnu.org/mpfr/mpfr-4.0.1.tar.gz.sig
wget https://ftpmirror.gnu.org/gmp/gmp-6.1.2.tar.bz2.sig
wget https://ftpmirror.gnu.org/mpc/mpc-1.1.0.tar.gz.sig
wget https://gcc.gnu.org/pub/gcc/infrastructure/sha512.sum
```

下载完成后，用以下命令校验：

```sh
sha512sum -c sha512.sum --ignore-missing
for i in *.sig; do gpg2 --auto-key-retrieve --verify-files "${i}"; done
```

第一个命令针对 isl 和 cloog 应显示“OK”，第二个命令应针对其他文件显示“Good signature”。

然后用下面的命令解压 tar 包：

```sh
for i in *.tar.gz; do tar -xzf $i; done
for i in *.tar.bz2; do tar -xjf $i; done
```

删除不再需要的压缩包：

```sh
rm -f *.tar.* sha512.sum
```

在开始编译之前，需要建立一些符号链接，操作如下：

```sh
cd binutils-*
ln -s ../isl-* isl
cd ..
cd gcc-*
ln -s ../isl-* isl
ln -s ../mpfr-* mpfr
ln -s ../gmp-* gmp
ln -s ../mpc-* mpc
ln -s ../cloog-* cloog
cd ..
```

编译源码
--------

现在我们需要构建两个包。第一个是 *binutils*，它包含链接器、汇编器以及其他有用的工具。

```sh
mkdir aarch64-binutils
cd aarch64-binutils
../binutils-*/configure --prefix=/usr/local/cross-compiler --target=aarch64-elf \
--enable-shared --enable-threads=posix --enable-libmpx --with-system-zlib --with-isl --enable-__cxa_atexit \
--disable-libunwind-exceptions --enable-clocale=gnu --disable-libstdcxx-pch --disable-libssp --enable-plugin \
--disable-linker-build-id --enable-lto --enable-install-libiberty --with-linker-hash-style=gnu --with-gnu-ld\
--enable-gnu-indirect-function --disable-multilib --disable-werror --enable-checking=release --enable-default-pie \
--enable-default-ssp --enable-gnu-unique-object
make -j4
make install
cd ..
```

第一个参数告诉 configure 脚本将构建安装到 `/usr/local/cross-compiler`。第二个参数指定目标架构，即我们要为其编译工具的架构。其余参数用于开启或关闭特定功能，不必过于关注。知道这些选项已为嵌入式系统编译器作了适当调整即可。

第二个包当然就是 *gcc 编译器* 本身。

```sh
mkdir aarch64-gcc
cd aarch64-gcc
../gcc-*/configure --prefix=/usr/local/cross-compiler --target=aarch64-elf --enable-languages=c \
--enable-shared --enable-threads=posix --enable-libmpx --with-system-zlib --with-isl --enable-__cxa_atexit \
--disable-libunwind-exceptions --enable-clocale=gnu --disable-libstdcxx-pch --disable-libssp --enable-plugin \
--disable-linker-build-id --enable-lto --enable-install-libiberty --with-linker-hash-style=gnu --with-gnu-ld\
--enable-gnu-indirect-function --disable-multilib --disable-werror --enable-checking=release --enable-default-pie \
--enable-default-ssp --enable-gnu-unique-object
make -j4 all-gcc
make install-gcc
cd ..
```

这里我们指定与之前相同的安装目录和目标架构。我们还告诉编译系统仅构建 C 语言编译器，否则 gcc 会支持许多我们不需要的语言，从而明显增加编译时间。其余参数与 binutils 相同。

现在查看 `/usr/local/cross-compiler` 目录下的 `bin` 文件夹，你应该能看到许多可执行文件。你可能还需要将该目录加入到你的 PATH 环境变量中。

```sh
$ ls /usr/local/cross-compiler/bin
aarch64-elf-addr2line  aarch64-elf-elfedit    aarch64-elf-gcc-ranlib  aarch64-elf-ld       aarch64-elf-ranlib
aarch64-elf-ar         aarch64-elf-gcc        aarch64-elf-gcov        aarch64-elf-ld.bfd   aarch64-elf-readelf
aarch64-elf-as         aarch64-elf-gcc-7.2.0  aarch64-elf-gcov-dump   aarch64-elf-nm       aarch64-elf-size
aarch64-elf-c++filt    aarch64-elf-gcc-ar     aarch64-elf-gcov-tool   aarch64-elf-objcopy  aarch64-elf-strings
aarch64-elf-cpp        aarch64-elf-gcc-nm     aarch64-elf-gprof       aarch64-elf-objdump  aarch64-elf-strip
```

我们关心的可执行文件有：
 - `aarch64-elf-as` —— 汇编器
 - `aarch64-elf-gcc` —— C 编译器
 - `aarch64-elf-ld` —— 链接器
 - `aarch64-elf-objcopy` —— 将 ELF 可执行文件转换为 IMG 格式
 - `aarch64-elf-objdump` —— 反汇编可执行文件的工具（用于调试）
 - `aarch64-elf-readelf` —— 用于转储可执行文件中节（section）和段（segment）的有用工具（用于调试）

如果你拥有上述六个可执行文件并且能运行它们而不出现错误信息，恭喜你！
你已具备本教程所需的全部工具，可以开始学习本系列教程。
