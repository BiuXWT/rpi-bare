教程 0A — PC 屏幕字体 (PC Screen Font)
=====================================

绘制像素图很有趣，但我们也需要在屏幕上显示字符。基本上字体就是为每个字符准备的位图。本教程选择使用 PC Screen Font（PSF）格式，正是 Linux 控制台所使用的格式。

更新：应很多请求，我添加了如何打印 UTF-8 字符串的演示。

Lfb.h, lfb.c
------------

`lfb_init()` 设置分辨率、色深和颜色通道顺序，并查询帧缓冲地址。

`lfb_print(x,y,s)` 使用固定大小的字形（glyph）和 PSF 字体在屏幕上显示字符串。

`lfb_proprint(x,y,s)` 使用比例字体（SSFN）在屏幕上显示字符串。

Font.psf
--------

字体文件。可以使用 `/usr/share/kbd/consolefonts` 下的任意文件。该格式不支持 Unicode 表；将字符映射到字形索引（而不是一对一映射）是留给你的练习。这个字体是从原始 IBM PC VGA 8x16 字体 ROM 生成的，包含 127 个字形。

Font.sfn
--------

PSF 的一个主要缺点是它不存储字形度量（glyph metrics）。为支持 UTF-8 字符串，你需要比例字体（例如 Latin 使用 8x16 位图，CJK 使用 16x16 等）。所以我添加了如何使用 [Scalable Screen Font](https://gitlab.com/bztsrc/scalable-font2) 的演示来解决这个问题。更多信息、示例字体和字体转换工具请参考 SSFN 仓库。

Makefile
--------

我添加了两个由 psf 和 sfn 字体生成的目标文件（object files）。这是一个将二进制文件包含并在 C 中引用的好例子。我使用以下命令查找符号标签：

```sh
$ aarch64-elf-readelf -s font_psf.o
        ... output removed for clarity ...
     2: 0000000000000820     0 NOTYPE  GLOBAL DEFAULT    1 _binary_font_psf_end
     3: 0000000000000000     0 NOTYPE  GLOBAL DEFAULT    1 _binary_font_psf_start
     4: 0000000000000820     0 NOTYPE  GLOBAL DEFAULT  ABS _binary_font_psf_size
```

主程序
----

非常简单：设置分辨率并显示字符串。先使用 PSF，然后使用 SSFN。
