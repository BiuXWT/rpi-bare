
教程 13 — 调试器（Debugger）
===========================

让我们在异常处理器中实现一个交互式调试器吧！既然有了 `printf()`，这并不困难。（如果你想要更健壮的跨平台库，可以参考 [mini debugger](https://gitlab.com/bztsrc/minidbg)）。

```sh
$ qemu-system-aarch64 -M raspi3b -kernel kernel8.img -serial stdio
Synchronous: Breakpoint instruction
> x
0007FFF0: 13 60 09 00  00 00 00 00  24 10 20 3F  00 00 00 00  .`......$. ?....
> i x30 x30+64
00080804: D2800000      movz      x0, #0x0
00080808: 94003D1C      bl        0x8FC78
0008080C: 94003ECF      bl        0x90348
00080810: D69F03E0      eret
00080814: D503201F        27 x nop
>
```

Dbg.h, dbg.c
------------

一个非常简洁的调试器（大约 300 行 C 代码）。

`breakpoint` 是一个新定义的关键字。我们可以在代码中的任何位置使用它来触发调试器。

`dbg_decodeexc()` 类似于第 11 章的 `exc_handler`，用于解码异常原因并打印信息。

`dbg_getline()` —— 又一个我们缺失的低级库函数。需要提供一种方法让用户编辑命令行，并在按下 <kbd>Enter</kbd> 时返回字符串。实现为一个最小版本的命令行编辑器。

`dbg_getoffs()` 解析命令行参数，接受十六进制或十进制数字，以及 "register+/-offset" 格式。

`dbg_main()` 是调试器的主循环。

Disasm.h
--------

由于该反汇编器体积小（约 64KB），且支持 ARMv8.2 指令集，并且仅依赖 `sprintf()`（我们已经实现），我决定在本教程中使用 [Universal Disassembler](https://gitlab.com/bztsrc/udisasm)。如果你不想把反汇编器编译进调试器，可在 `dbg.c` 顶部将 `DISASSEMBLER` 宏定义为 0。

启动
-----

我们的 `_vector` 向量表有所不同：需要把寄存器保存到内存（通过 `dbg_saveregs`），打印异常原因，并调用小调试器的主循环。

主程序
----

我们将在 C 代码中测试新定义的 `breakpoint` 关键字。
