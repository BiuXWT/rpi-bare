Bare Metal Programming on Raspberry Pi 3
========================================

你好！本教程系列面向那些希望为 Raspberry Pi 编译并运行裸机（bare metal）程序的读者。

目标读者是对该硬件不太熟悉的业余操作系统开发者。我会给出如何完成一些基础任务的示例，例如向串口控制台输出、读取按键、设置屏幕分辨率并向线性帧缓冲绘图。
我还会演示如何获取硬件序列号、使用硬件支持的随机数生成器，以及如何从启动分区读取文件。

这并不是一本关于如何编写完整操作系统的教程。我不会详细讲解内存管理、虚拟文件系统或如何实现多任务等主题。如果你打算为 Raspberry Pi 编写自己的操作系统，
我建议在继续之前先做一些相关研究。本教程严格聚焦于与硬件接口的交互，而非操作系统理论。对于完整的操作系统教程，我推荐阅读 [raspberry-pi-os](https://github.com/s-matyukevich/raspberry-pi-os)。

我假定你已经具备一定的 GNU/Linux 使用经验，知道如何编译程序以及如何创建磁盘与文件系统映像。我不会详细覆盖这些内容，但会给出一些关于如何为此架构设置交叉编译器的提示。

为什么选择 Raspberry Pi 3？
----------------------------

我选择这块开发板有几个原因：首先，它便宜且易于获取；其次，它是 64 位机器。我早已放弃为 32 位编程，很大一部分原因是 64 位的地址空间巨大，
它甚至比存储容量还大，这使得我们能使用一些有趣的新方案；第三，它的外设大多通过 MMIO 暴露，编程相对简洁。

如果你需要 32 位教程，我推荐：

[Cambridge tutorials](http://www.cl.cam.ac.uk/projects/raspberrypi/tutorials/os/)（仅汇编与 32 位），

[David Welch's tutorials](https://github.com/dwelch67/raspberrypi)（主要为 C，含部分 64 位示例），

[Peter Lemon's tutorials](https://github.com/PeterLemon/RaspberryPi)（仅汇编，也有 64 位内容），以及

[Leon de Boer's tutorials](https://github.com/LdB-ECM/Raspberry-Pi)（C 与汇编，含更复杂的实例如 USB 与 OpenGL）。

关于 Raspberry Pi 4？
---------------------

硬件和外设大致相同，唯一主要差别是 MMIO_BASE 地址不同（就本教程关注的内容而言，大多数差异对我们影响不大）。关于 RPi4，我推荐：

[rpi4-osdev tutorials](https://isometimes.github.io/rpi4-osdev)

为什么不使用 C++？
------------------

在 "freestanding" 模式下，C 语言允许我们直接面向硬件开发。C++ 则通常需要运行时库，这使得直接裸机编程变得复杂。如果你确实想用 C++，
可以参考优秀的 [Circle C++](https://github.com/rsta2/circle) 库，它不仅包含必需的 C++ 运行时，还实现了本教程中将讨论的许多 Raspberry Pi 功能（甚至更多）。

为什么不使用 Rust？
-------------------

这是个人观点：相较于 C，Rust 的语言层级和语法更复杂，对于裸机场景可能显得过于高级。但如果你提供所需的运行时库，
完全可以使用 Rust。我的多平台引导加载程序也包含一个 [示例 Rust 内核](https://gitlab.com/bztsrc/bootboot)，并且 @andre-richter 已将这些教程移植到了 Rust，
其 [Rust 仓库](https://github.com/rust-embedded/rust-raspi3-OS-tutorials) 对于有兴趣的人是一个很好的起点。

在 [ycombinator](https://news.ycombinator.com/item?id=24637129) 上有人对此提出过问题。首先，请注意我在文中表明这是“我的个人观点”；其次，
如果你觉得点击 "Rust port" 链接太复杂了，那么可能低级编程并不适合你这个爱好。

先决条件
---------

在开始之前，你需要一个交叉编译器（详见 `00_crosscompiler` 目录）以及一张在 FAT 文件系统上带有 [固件文件](https://github.com/raspberrypi/firmware/tree/master/boot) 的 Micro SD 卡。

每个目录都带有 `Makefile.gcc` 和 `Makefile.clang`。确保 `Makefile` 的符号链接指向与你所选交叉编译器对应的版本。特别感谢 [@laroche](https://github.com/laroche) 使用 Clang 对这些教程做过测试。

我建议准备一个 [Micro SD 卡 USB 适配器](http://media.kingston.com/images/products/prodReader-FCR-MRG2-img.jpg)（许多厂商会随卡附送适配器），
这样你可以像使用 U 盘那样将卡连接到台式机上，无需特殊读卡器接口。如果你不喜欢使用 `dd`，我推荐 [USBImager](https://gitlab.com/bztsrc/usbimager)，
它是一个简单的 GUI 工具，并提供适用于 Windows、MacOSX 和 Linux 的可移植可执行文件。

你可以在 SD 卡上创建一个 MBR 分区表，并使用 LBA FAT32（类型 0x0C）格式化分区，然后把 *bootcode.bin*、*start.elf* 和 *fixup.dat* 复制到根目录。
或者，你也可以下载一个 Raspbian 镜像，把它 `dd` 到 SD 卡，挂载并删除不需要的 .img 文件。关键点是你需要用本教程生成 `kernel8.img`，并把它复制到 SD 卡根目录，且不要有其它 `.img` 文件存在。

我也建议准备一个 [USB 串口调试线](https://www.adafruit.com/product/954)。把它接到 GPIO 的 14/15 引脚，然后在台式机上运行 minicom：

```sh
minicom -b 115200 -D /dev/ttyUSB0
```

模拟（Emulation）
-----------------

遗憾的是，官方 qemu 二进制还不支持 Raspberry Pi 3。不过好消息是我已经为其实现了支持，所以很快就会合并（更新：已在 [qemu 2.12](https://wiki.qemu.org/ChangeLog/2.12#ARM) 中提供）。在此之前，你需要从最新源码编译 qemu。编译完成后可以用：

```sh
qemu-system-aarch64 -M raspi3b -kernel kernel8.img -serial stdio
```

或者（针对文件系统章节）

```sh
qemu-system-aarch64 -M raspi3b -kernel kernel8.img -drive file=$(yourimagefile),if=sd,format=raw -serial stdio
```

**-M raspi3b**
第一个参数告诉 qemu 模拟 Raspberry Pi 3 Model B 硬件。

**-kernel kernel8.img**
第二个参数指定要使用的内核文件名。

**-drive file=$(yourimagefile),if=sd,format=raw**
在第二种情况下，该参数指定 SD 卡镜像文件，镜像也可以是标准的 Raspbian 镜像。

**-serial stdio**

**-serial null -serial stdio**
最后的参数将模拟的 UART0 重定向到运行 qemu 的终端的标准输入/输出，使得所有串口输出会显示在终端上，终端输入也会传递给虚拟机。仅在第 05 章及之后有效，因为 UART1 默认不被重定向。如需重定向 UART1，可以添加类似：
`-chardev socket,host=localhost,port=1111,id=aux -serial chardev:aux`（感谢 [@godmar](https://github.com/godmar) 提供信息），
或者简单地使用两个 `-serial` 参数（感谢 [@cirosantilli](https://github.com/cirosantilli)）。

**!!!WARNING!!!** Qemu 的仿真非常基础，仅模拟最常见的外设！ **!!!WARNING!!!**

关于硬件
--------

互联网上有大量关于 Raspberry Pi 3 硬件的详细描述，这里我只简要介绍基础内容。

该开发板搭载了 [BCM2837 SoC](https://github.com/raspberrypi/documentation/tree/master/hardware/raspberrypi/bcm2837) 芯片，包含：

 - VideoCore GPU
 - ARM-Cortex-A53 CPU（ARMv8）
 - 若干 MMIO 映射的外设

有趣的是，CPU 并不是板上的第一个执行实体。上电后，GPU 首先运行并执行 bootcode.bin 中的初始化代码，随后加载并执行 start.elf。
start.elf 不是 ARM 可执行文件，而是为 GPU 编译的程序。start.elf 会查找以 `kernel` 开头并以 `.img` 结尾的不同 ARM 可执行文件。
由于我们将以 AArch64 模式编写 CPU 代码，只需要 `kernel8.img`，这是它最后查找的文件。一旦加载完成，GPU 会触发 ARM 处理器的复位线，
ARM 处理器将从地址 0x80000（更准确地说是从地址 0，但 GPU 会先在该处放置一段 ARM 初始化与跳转代码）开始执行。

Raspberry Pi 3 配备 1G RAM，CPU 与 GPU 共享内存，这意味着两者可以读取对方写入的内存。为避免混淆，建立了所谓的 [mailbox 接口](https://github.com/raspberrypi/firmware/wiki/Mailboxes)。
CPU 将消息写入 mailbox，并通知 GPU 去读取；GPU（知道消息位于内存中）解析请求并将响应放在同一地址，CPU 需要轮询内存以判定 GPU 是否完成，然后读取响应。

类似地，所有外设都通过内存与 CPU 进行通信。每个外设都有从 0x3F000000 起的专用内存地址，但这些并非实际 RAM（称为内存映射 IO，MMIO）。
这些设备通常要求以 32 位单位在 4 字节对齐地址上进行读写（即 word），并拥有控制/状态寄存器和数据寄存器。不幸的是 Broadcom（SoC 厂商）的文档一直较差，
我们主要依赖 BCM2835 的文档作为参考，它与 BCM2837 足够接近。

CPU 还有内存管理单元（MMU），允许创建虚拟地址空间。将 MMIO 地址映射到虚拟地址空间时需谨慎并正确配置相应寄存器。

一些比较常用的 MMIO 地址包括：
```
0x3F003000 - System Timer
0x3F00B000 - Interrupt controller
0x3F00B880 - VideoCore mailbox
0x3F100000 - Power management
0x3F104000 - Random Number Generator
0x3F200000 - General Purpose IO controller
0x3F201000 - UART0 (serial port, PL011)
0x3F215000 - UART1 (serial port, AUX mini UART)
0x3F300000 - External Mass Media Controller (SD card reader)
0x3F980000 - Universal Serial Bus controller
```
更多信息请参阅 Raspberry Pi 固件维基和 GitHub 上的文档。

https://github.com/raspberrypi

祝你使用 Raspberry Pi 破解硬件愉快！:-)

bzt
