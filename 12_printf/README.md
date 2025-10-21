
教程 12 — 实现 printf
=====================

在改进异常处理之前，我们需要一些在 C 标准库中常见的函数。因为这是裸机编程，我们没有 libc，因此需要自己实现 `printf()`。

```sh
$ qemu-system-aarch64 -M raspi3b -kernel kernel8.img -serial stdio
Hello World!
This is character 'A', a hex number: 7FFF and in decimal: 32767
Padding test: '00007FFF', '    -123'
```

Sprintf.h, sprintf.c
--------------------

这是有趣的部分。我们大量依赖编译器对可变长度参数列表的支持。和本系列教程中其他实现一样，这并非完整功能的 `sprintf`，而是最小化实现，支持 '%s'、'%c'、'%d' 和 '%x'。填充（padding）功能有限，仅支持十六进制的前导零和十进制的前导空格（右对齐）。

`sprintf(dst, fmt, ...)` 与 printf 类似，但将结果存到字符串中。

`vsprintf(dst, fmt, va)` 接受一个参数列表对象（va_list）作为变参的变体。

Uart.h, uart.c
-------------

`printf(fmt, ...)` 就是我们在 C 库中熟悉的函数。使用上面的 `sprintf` 将格式化字符串写入缓冲区，然后像 `uart_puts()` 一样输出字符串。由于支持了 '%x'，`uart_hex()` 就不再需要，因此已移除。

启动
-----

虽然我们不会使用浮点数，但编译器内置函数可能会用到浮点相关指令。因此需要启用 FPU 协处理器以避免出现“未定义指令”异常。此外，由于还没有完善的异常处理程序，本章使用了一个占位的 `exc_handler` 桩函数。

主程序
----

我们测试自己的 `printf` 实现。
