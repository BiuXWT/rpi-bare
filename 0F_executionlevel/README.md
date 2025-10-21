
教程 0F — 执行级别（Execution levels）
========================================

在进入虚拟内存之前，我们必须讨论执行级别（execution levels）。每个级别都有自己的内存转换表（memory translation tables），因此知道当前使用的是哪个级别至关重要。本教程用于确认我们处于监督级（Supervisor），即 EL1。QEMU 可能在 EL1 启动机器，但真实的 Raspberry Pi 硬件通常从虚拟机管理器级（hypervisor），即 EL2 引导。在 QEMU 下可以使用 "-d int" 来调试级别切换。

```sh
$ qemu-system-aarch64 -M raspi3b -kernel kernel8.img -serial stdio -d int
Exception return from AArch64 EL2 to AArch64 EL1 PC 0x8004c
Current EL is: 00000001
```

启动
-----

我在汇编中添加了一些代码，用于在我们不在监督级时改变执行级别。但在此之前，我们必须授予对计数器寄存器的访问权限（这些寄存器被 `wait_msec()` 使用），并告诉 CPU 我们希望在 EL1 上运行 AArch64 模式。最后，我们伪造一次异常返回来真正切换级别。

注意：为完整性，我也添加了 EL3 的相关代码，参见 [Issue #6](https://github.com/bztsrc/raspi3-tutorial/issues/6)，尽管通常 Raspberry 在 EL2 下运行 `kernel8.img`。通过某些 `config.txt` 配置，你也可以让其在 EL3 运行（感谢 [@btauro](https://github.com/btauro) 提供的信息）。

主程序
----

我们查询当前的执行级别，然后将其显示在串口控制台上。
