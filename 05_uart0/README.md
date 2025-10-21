
教程 05 — UART0，PL011
======================

本教程与第 04 章相同，但将序列号打印到 UART0。由于 UART0 更容易与 QEMU 一起使用，示例如下：

```sh
$ qemu-system-aarch64 -M raspi3b -kernel kernel8.img -serial stdio
My serial number is: 0000000000000000
```

Uart.h, uart.c
--------------

在我们可以使用波特率除数（rate divisor）值之前，必须为 PL011 确定一个有效的时钟频率。这是通过 mailbox 完成的，使用与之前相同的属性通道。
除此之外，该接口与 UART1 的实现相同。

主程序
----

我们查询开发板的序列号，然后将其显示在串口控制台上。
