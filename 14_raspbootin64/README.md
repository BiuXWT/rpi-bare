
教程 14 — Raspbootin64
======================

由于频繁更换 SD 卡既麻烦又可能损坏卡片，我们创建了一个 kernel8.img，它可以通过串口加载真正的 kernel8.img。

本教程是著名串口引导程序 [raspbootin](https://github.com/mrvn/raspbootin) 的 64 位重写版本。我这里只提供引导器的一部分——在 RPi 上运行的内核接收端（kernel receiver）。关于在 PC 上运行的发送端，请参见原始的 [raspbootcom](https://github.com/mrvn/raspbootin/blob/master/raspbootcom/raspbootcom.cc) 工具。

如果你想从 Windows 或 MacOSX 发送内核，或更喜欢 GUI 工具，建议使用 [USBImager](https://gitlab.com/bztsrc/usbimager) 并使用 `-S`（大写）标志。此外，[@milanvidakovic](https://github.com/milanvidakovic) 分享了一个 Java 版本的内核发送工具 [Raspbootin64Client](https://github.com/milanvidakovic/Raspbootin64Client)。

为了把新内核加载到相同地址，我们必须把自己移动出那片内存区域，这称为链式加载（chain loading）：一段代码将下一段代码加载到相同的内存位置，因此后加载的代码会认为是固件加载的。为实现这一点，我们这次使用了不同的链接地址；由于 GPU 无论如何都会把我们加载到 0x80000，因此我们必须把代码复制到该链接地址。完成后，0x80000 处的内存必须可被新内核使用。

我们还要尽可能减小引导器的体积，因为它会被新加载的代码所覆盖。通过移除 `uart_puts()` 等函数，我把引导器体积缩小到 1024 字节以下。这样可以保证链接地址 0x80000 - 1024 是安全的，引导器不会与加载地址重叠。你可以用以下命令检查：

```sh
$ aarch64-elf-readelf -s kernel8.elf | grep __bss_end
    27: 000000000007ffb0     0 NOTYPE  GLOBAL DEFAULT    4 __bss_end
```

启动
-----

我们必须保存固件传入的寄存器参数，并添加循环以将代码重定位到应该加载的位置。最后，由于 gcc 生成的是基于 PC（RIP）相对的跳转，我们必须调整分支指令以跳转到已重定位的 C 代码。

感谢 [@mrvn](https://github.com/mrvn) 提醒：如果不重定位而直接运行自旋循环会很危险。由于固件的更改，这段代码只在 BSP（引导核心）上运行，这就是为什么之前没人发现问题的原因。

链接器脚本
------

这次我们使用不同的链接地址。类似于计算 bss 大小的方式，我们计算代码大小以确定需要复制多少字节。

主程序
----

我们打印 'RBIN64'，通过串口接收新的内核，并将其保存到 start.elf 本应加载的位置。完成后，我们恢复参数并使用绝对地址跳转到新内核。
