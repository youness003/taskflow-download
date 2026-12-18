# TaskFlow for Windows

TaskFlow is a task manager with a task list, a Kanban board, categories, priorities and due dates. This repository holds the Windows installer. The source code is private.

**[Download TaskFlow-Setup-1.0.0.exe](https://github.com/youness003/taskflow-download/releases/download/v1.0.0/TaskFlow-Setup-1.0.0.exe)** (108 MB, Windows 10 or 11, 64-bit)

You can also use TaskFlow in a browser at [todolist-yns.vercel.app](https://todolist-yns.vercel.app). The Windows app uses the same account and the same tasks.

![TaskFlow for Windows, board in dark mode](screenshot.png)

## Install

1. Download the installer above and run it. It installs for your Windows user only, so you don't need administrator rights. It adds a Start menu entry and a desktop shortcut.
2. The installer isn't code-signed yet, so Windows SmartScreen may show **"Windows protected your PC"**. Click **More info**, then **Run anyway**.
3. Sign in with your TaskFlow account, or create one.

To uninstall, open **Settings → Apps → Installed apps**, find **TaskFlow**, and choose **Uninstall**.

## Verify the download

SHA-256 of `TaskFlow-Setup-1.0.0.exe`:

```
813A16C212EC1704EBE564BAC5B428822622D81AF1CD8A9853F5933DE33E9501
```

In PowerShell:

```powershell
Get-FileHash .\TaskFlow-Setup-1.0.0.exe -Algorithm SHA256
```

## Privacy and security

The app opens the TaskFlow website in its own window. It contains no passwords or keys and never connects to the database directly. Your tasks are stored online, so you need an internet connection.

Made by Youness Kourri · [Portfolio](https://ynskourri.vercel.app/projects/taskflow-desktop)
