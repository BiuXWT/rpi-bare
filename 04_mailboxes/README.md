
教程 04 — Mailboxes（邮箱接口）
================================

在继续使用 UART0 之前，我们需要 mailbox（邮箱）接口。因此在本教程中介绍 mailbox 接口。
我们将使用它来查询开发板的序列号并将其通过 UART1 打印出来。

注意：QEMU 默认不会把 UART1 重定向到终端，只有 UART0 会被重定向，因此在运行 QEMU 时需要使用 `-serial null -serial stdio`。

Uart.h, uart.c
--------------

`uart_hex(d)` 以十六进制格式打印一个二进制值。

Mbox.h, mbox.c
--------------

Mailbox 接口。首先我们在 `mbox` 数组中填充消息，然后调用 `mbox_call(ch)`，将消息传递给 GPU，同时指定 mailbox 通道。
在本例中我们使用了[属性通道](https://github.com/raspberrypi/firmware/wiki/Mailbox-property-interface)，该通道要求消息按如下格式组织：

```
 0. 消息大小（字节数），(x+1)*4
 1. MBOX_REQUEST 魔数，表示这是一个请求消息
 2-x. 标签（tags）
 x+1. MBOX_TAG_LAST 魔数，表示没有更多标签
```

每个标签的格式如下：

```
 n+0. 标签标识符
 n+1. 值缓冲区大小（字节数）
 n+2. 必须为零
 n+3. 可选的值缓冲区
```

主程序
----

我们查询开发板的序列号，然后将其显示在串口控制台上。
