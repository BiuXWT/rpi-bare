
教程 0C — 目录（Directory）
===========================

既然我们可以从存储设备加载扇区，接下来就可以将其解析为文件系统。本教程演示如何列出 FAT16 或 FAT32 分区的根目录条目。

```sh
$ qemu-system-aarch64 -M raspi3b -drive file=test.dd,if=sd,format=raw -serial stdio
        ... output removed for clarity ...
MBR disk identifier: 12345678
FAT partition starts at: 00000008
        ... output removed for clarity ...
FAT type: FAT16
FAT number of root diretory entries: 00000200
FAT root directory LBA: 00000034
        ... output removed for clarity ...
Attrib Cluster  Size     Name
...L.. 00000000 00000000 EFI System 
....D. 00000003 00000000 FOLDER     
.....A 00000171 0000C448 BOOTCODEBIN
.....A 0000018A 000019B3 FIXUP   DAT
.....A 0000018E 00001B10 KERNEL8 IMG
.....A 00000192 000005D6 LICENC~1BRO
.....A 00000193 002B2424 START   ELF
```

Fat.h, fat.c
------------

这个章节相对简单且有较好的文档。我们需要读取 MBR，定位我们的分区，并加载它的第一个扇区（卷引导记录，Volume Boot Record）。该引导记录包含 BIOS 参数块（BPB），用于描述 FAT 文件系统。

`fat_getpartition()` 读取并检查第一个 MBR 分区的引导记录。

`fat_listdirectory()` 列出卷的根目录条目。

主程序
----

一旦我们初始化了 EMMC 以读取扇区，就加载第一个分区的引导记录。如果 BPB 描述的是有效的 FAT 分区，程序将列出其中的根目录条目。
