
教程 0E — 初始内存盘（Initial RamDisk）
=======================================

许多操作系统在引导时使用初始内存盘（initrd）将文件加载到内存中。我之所以写这个教程，是因为许多业余操作系统开发者并未学会如何正确地制作和加载 initrd。

首先，我们不会重新发明轮子或设计一种新的格式与糟糕的镜像生成工具。我们将使用 POSIX 标准的 `tar` 工具和 `cpio` 工具来创建 initrd。前者更直观，后者是 Linux 常用的方式。

Tar 的格式非常简单：首先是 512 字节的头部，包含文件元信息，随后是文件内容，并用零字节填充以对齐到 512 字节的倍数。对于归档中的每个文件都重复这一结构。

Cpio 类似但头部长度可变，并且文件内容不进行填充。

如果你想要压缩的 initrd，可以使用例如 [tinf](https://bitbucket.org/jibsen/tinf) 这样的库进行解压（inflate）。解压后的缓冲区可以用本文描述的方法解析。

其次，关于将 ramdisk 加载到内存，我们有几种选择：

### 自行加载文件
你可以使用前一章的 `fat_readfile()`。在这种情况下，initrd 的地址将由该函数返回。

### 让 GPU 来加载
你可以在 `config.txt` 中告诉 start.elf 为你加载 initrd。这样你就不需要 SD 卡读取器或 FAT 解析器，内核会更小。关于 [config.txt](https://www.raspberrypi.org/documentation/configuration/config-txt/boot.md)，有两个选项：

`ramfsfile=(filename)` — 这会在内核加载后加载 (filename)。你可以通过链接脚本定义的标签 `&_end` 访问它。

`initramfs (filename) (address)` — 将 (filename) 加载到指定地址，你可以通过 *(address)* 访问它。

### 静态链接
这不太实用，因为每次更改 initrd 都需要重新构建内核。但它是最简单的方法，为了保持教程简单我们将使用这种方法。你可以通过标签 `*_binary_ramdisk_start*` 访问 initrd。

Makefile
--------
我添加了一个 `rd.o` 规则将归档转换为目标文件（object file）。我还添加了：

`make tar` —— 创建 tar 格式的归档

`make cpio` —— 创建 cpio hpodc 格式的归档。

因此在编译时，你要么使用 `make tar all`，要么使用 `make cpio all`。

Initrd.h, initrd.c
------------------

`initrd_list(buf)` 列出缓冲区中归档的内容，会自动检测格式。

主程序
----

我们初始化控制台，然后将 initrd 缓冲区传给列出函数（lister）。
