教程 01 — 最小示例
====================

这里我们不会做复杂的事情，只是测试我们的工具链。生成的 `kernel8.img` 应能在 Raspberry Pi 上启动，
并让 CPU 核心进入一个无限循环。你可以用下面的命令在 QEMU 中检查：

```sh
$ qemu-system-aarch64 -M raspi3b -kernel kernel8.img -d in_asm
        ... output removed for clarity, last line: ...
0x0000000000080004:  17ffffff      b #-0x4 (addr 0x80000)
```

启动
-----

当控制权传递给 `kernel8.img` 时，运行环境尚未准备好以直接运行 C 代码。因此我们必须用汇编实现一个小的前导代码（preamble）。
由于这是第一个非常简单的教程，目前仅包含汇编部分，还没有 C 代码。

注意：CPU 有 4 个核心。此时所有核心都执行相同的无限循环。

Makefile
--------

我们的 Makefile 非常简单。我们编译 `start.S`，因为这是唯一的源文件。然后在链接阶段使用 `linker.ld` 脚本进行链接。最后将生成的 ELF 可执行文件转换为原始镜像（raw image）。

链接器脚本
-----------

同样也很简单。我们只需设置内核 `kernel8.img` 被加载的基地址，并把我们唯一的 section 放到那里。重要提示：
对于 AArch64，加载地址是 **0x80000**，而不是 AArch32 中常见的 **0x8000**。

