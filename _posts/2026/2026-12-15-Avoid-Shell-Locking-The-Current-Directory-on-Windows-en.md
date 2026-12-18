---
title: Avoiding Shells on Windows Holding Directory Handles That Prevent Directory Deletion
date: "2026-12-14 20:28:00"
tags: [Windows, docs]
category: blog
---

A long time ago, I noticed that launching Windows Terminal from the right-click menu in File Explorer caused the opened directory to be held, making it impossible to delete the directory. Half a year ago, I reported this issue to PowerShell, but the problem is actually in Windows rather than PowerShell. Over the past few days, I investigated further and arrived at some useful findings and conclusions.

<!-- more -->

When starting a program with `CreateProcess`, the `lpCurrentDirectory` parameter specifies the working directory of the launched program. Windows' process startup code opens this directory, and because it is opened in a non-shared mode, the directory cannot be deleted until the process exits.

This handle is actually stored in the PEB (`peb->ProcessParameters->CurrentDirectory.Handle`), and there is no public way to access the handle itself. The only way to release it is for the launched program to call `SetCurrentDirectory` itself and switch its working directory to another one.

Fortunately, PowerShell has built-in ways to access Win32 APIs, so this problem can be solved fairly simply: add the following line to the end of Microsoft.PowerShell_profile.ps1:

```powershell
[Environment]::CurrentDirectory=$env:USERPROFILE
```

After PowerShell starts, it executes this after initialization, switching the working directory to the user directory and thereby releasing the handle to the current directory. It runs later than PowerShell obtains the working directory, so it does not affect normal use.

For PowerShell, since it maintains its own working-directory mechanism, the process-level working directory itself is meaningless and can cause errors; this has already been documented: [Get-Location - Notes](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-location?view=powershell-7.6#notes). As a shell, PowerShell already sets the correct working directory for any child process. Only code in other languages loaded inside the PowerShell process risks depending on the process working directory, so there is no need to worry too much about breaking existing workflows.

In fact, PowerShell 7.0 happened to add a `-WorkingDirectory` parameter to explicitly specify PowerShell's working directory regardless of the value of `lpCurrentDirectory`, but getting terminals to support this parameter is troublesome (the terminal would need to stop using `lpCurrentDirectory`, construct the command line itself, and pass it to PowerShell), so having PowerShell call `SetCurrentDirectory` itself is more practical.

For other shells, the solution is either for the shell itself to provide a similar feature, or for the terminal to inject into the shell process and then call `SetCurrentDirectory` at an appropriate time to release the handle.

In addition, it is not only shells that hold handles; the terminal process itself may also hold a handle. When a terminal's right-click menu extension wants to pass the current directory to the terminal, the usual approach is likewise to use the `lpCurrentDirectory` parameter to pass it to `CreateProcess` when launching the terminal. But this causes the terminal process to hold the handle.

There are two solutions. The first is for the terminal to also call `SetCurrentDirectory` to release the handle. The second is to make `lpCurrentDirectory` not point to the current directory, but instead be a null pointer (inheriting the right-click menu's working directory) or another safe directory, and then pass the current directory to the terminal via a command-line parameter. For other reasons, Windows Terminal has long supported the `--startingDirectory` parameter, so it does not hold the handle.
