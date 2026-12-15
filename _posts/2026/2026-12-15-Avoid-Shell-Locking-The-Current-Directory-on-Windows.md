---
title: 避免Shell在Windows上占用目录导致目录不能被删除
date: "2026-12-15 20:28:00"
tags: [Windows, docs]
category: blog
---

很久之前，我发现在文件资源管理器用右键菜单启动Windows Terminal会导致打开的目录被占用，导致目录无法删除。半年前，我向PowerShell报告了这个问题，但问题实际上在Windows而不是PowerShell。这几天我进行了更进一步的调查，得到了一些不错的经验和结论。

<!-- more -->

使用 `CreateProcess` 启动程序时，`lpCurrentDirectory` 参数用于指定的被启动程序的工作目录。Windows的进程启动代码会打开这个目录，由于使用的是非共享的打开方式，目录直到进程关闭前都不能被删除。

这个句柄实际上在 PEB 里储存（`peb->ProcessParameters->CurrentDirectory.Handle`），并且没有公开的方法能访问到句柄本身。想释放它的唯一方法是被启动的程序自己调用 `SetCurrentDirectory` 把工作目录换一个。

还好PowerShell内置了访问Win32 API的方法，所以这个问题可以比较简单的解决：在Microsoft.PowerShell_profile.ps1的末尾添加一行：

```powershell
[System.IO.Directory]::SetCurrentDirectory($env:USERPROFILE)
```

Powershell启动后，会在初始化后执行它，把工作目录切换到用户目录，从而释放了当前目录的句柄。它的执行晚于PowerShell获得工作目录，因此不影响正常使用。

对于PowerShell来说，由于它自己维护了一套工作目录机制，因此进程级的工作目录本身就没有意义并且会导致错误，这点已经被文档记录了：[Get-Location - Notes](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-location?view=powershell-7.6#notes)。PowerShell作为Shell，对于任何子进程都已经设置了正确的工作目录，只有PowerShell进程内加载的非PowerShell程序的代码有依赖进程工作目录的风险，所以不需要过于担心是否会破坏现有工作流。

实际上，PowerShell 7.0恰好增加了一个参数 `-WorkingDirectory` 用于显式指定PowerShell的工作目录而无关 `lpCurrentDirectory` 的值，但要让终端支持这个参数很麻烦（终端需要放弃使用 `lpCurrentDirectory`，自己把命令行拼出来然后传给 PowerShell），所以还是让PowerShell自己调用 `SetCurrentDirectory` 更实用一点。

对于其他Shell，解决方案要么是Shell自己提供一个类似的功能，要么只能让终端注入Shell进程，然后在合适的时候调用 `SetCurrentDirectory` 释放句柄。

此外，不光Shell会占用句柄，实际上终端进程本身也可能占用句柄：终端的右键菜单扩展想要传递当前目录给终端，一般的方案也同样是使用 `lpCurrentDirectory` 参数传递给 `CreateProcess` 启动终端。但这就会导致终端进程占用句柄。

解决方案有两个，第一种方案是终端也调用 `SetCurrentDirectory` 把句柄释放掉，第二种方式是让 `lpCurrentDirectory` 不指向当前目录，而是空指针（继承右键菜单的工作目录）或者其他安全目录，然后将当前目录使用命令行参数传递给终端。Windows Terminal出于其他原因也已经早早支持了 `--startingDirectory` 参数，做到了不占用。
