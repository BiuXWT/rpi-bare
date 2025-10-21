教程 11 — 异常处理（Exceptions）
==================================

上一次我们使用了一个非常简单的地址翻译方案，但在实际应用中通常需要更复杂的处理。手动盲写页表并不容易，因此这次我们将增加异常处理程序（exception handlers），用于在发生异常时打印一些系统寄存器，以便定位翻译表中的问题。

```sh
$ qemu-system-aarch64 -M raspi3b -kernel kernel8.img -serial stdio
Synchronous: Data abort, same EL, Translation fault at level 2:
  ESR_EL1 0000000096000006 ELR_EL1 0000000000080D7C
 SPSR_EL1 00000000200003C4 FAR_EL1 FFFFFFFFFF000000
```

上述输出中，ESR_EL1 告诉我们发生了数据异常（Data Abort），原因是在第 2 级的翻译表出错。触发异常的指令地址为 0x80D7C，试图访问内存地址 0xFFFFFFFFFF000000。

向量表与 AMD64 的 IDT 非常相似，但有两个区别：首先，没有像 sidt 这样的专门指令，而是通过系统寄存器保存向量表地址；其次，我们传递的不是一个地址表，而是实际代码的地址。因此向量表的每个“条目”都更大，是一些小的汇编桩（stub），用于设置参数然后跳转到通用的处理函数。

在 AMD64 上每种异常有 32 个入口点；在 AArch 上通常只有一个入口，你可以从系统寄存器中读取异常代码。考虑到大多数操作系统都会为异常设置代码并跳转到通用处理器，这反而简化了实现。

Exc.c
-----

`exc_handler()` 是一个简单的异常处理程序，它转储寄存器并对 ESR_EL1 进行（部分）解码。目前我们仅停止 CPU，因为还没有实现从异常恢复的机制。关于异常综合寄存器（Exception Syndrome Register）的完整说明见 ARM DDI0487B_b 的 D10.2.28 节。

启动
-----

在切换到监督模式（supervisor mode）之前，我们设置 `vbar_el1`。所有的处理程序必须按正确的对齐方式放置。QEMU 对此不太严格，但真实硬件会要求严格对齐。

`_vectors` 是异常处理向量表，包含小的汇编桩，每个桩都会调用 C 语言的 `exc_handler()`。

主程序
----

我们设置页表翻译，然后有意引用一个未映射的地址来触发异常，以测试异常处理逻辑。

```sh
$ qemu-system-aarch64 -M raspi3b -kernel kernel8.img -serial stdio
Synchronous: Data abort, same EL, Translation fault at level 2:
  ESR_EL1 0000000096000006 ELR_EL1 0000000000080D7C
 SPSR_EL1 00000000200003C4 FAR_EL1 FFFFFFFFFF000000
```

这里 ESR_EL1 告诉我们发生的是一次数据异常（Data Abort），原因是在第 2 级的页表翻译出错。
触发异常的指令地址为 0x80D7C，试图访问的内存地址为 0xFFFFFFFFFF000000。

向量表与 AMD64 的中断描述表 (IDT) 非常相似，但有两个不同点：第一，没有像 sidt 那样的专用指令来获取表地址，
而是用一个系统寄存器保存向量表的地址；第二，我们传递的不是一个地址表，而是实际代码的地址。因此向量表的每个“项”更大，
由一些小的汇编桩组成，用于设置参数并跳转到通用的处理函数。

在 AMD64 上，每种异常通常有 32 个入口点；在 AArch 架构上通常只有一个入口，你可以从系统寄存器中读取异常代码。
考虑到大多数操作系统会为异常设置代码并跳转到通用处理函数，这反而简化了实现。

Exc.c
-----

`exc_handler()` 是一个简单的异常处理程序，会转储寄存器并（部分）解码 ESR_EL1。目前我们只是停止 CPU，
因为还没有实现从异常中恢复的机制。关于异常综合寄存器（Exception Syndrome Register）的完整说明，请参见 ARM DDI0487B_b 手册的 D10.2.28 节。

Start
-----

在切换到监督模式（supervisor mode）之前，我们设置了 `vbar_el1`。所有的处理程序必须按要求对齐。
QEMU 对对齐不是很严格，但真实硬件会有严格要求。

`_vectors` 是异常处理向量表，包含一些小的汇编桩，每个桩都会调用 C 语言中的 `exc_handler()`。

Main
----

我们设置页表翻译，然后故意引用一个未映射的地址以触发异常，用来测试异常处理逻辑。
