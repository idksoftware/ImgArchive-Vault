# What are command line tools

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/800949065/What+are+command+line+tools>

* * *

# **Introduction**

Before Windows, most operating systems used terminals, typically 132 characters by 25 or 80 lines. The VT100 was one of the most common. To run programs or manage the system you had to type commands. Windows introduced a graphical user interface to make the system easier for novice users; Unix adopted the X Window System. The physical display terminal became redundant. Almost all Windows and Unix commands still run from a terminal, so GUIs include a window that emulates the VT100 called a command terminal. Some call it a console window; others call it a shell window. Modern operating systems can all display a command terminal.

# Command Terminals by Operating System

The three most used operating systems are:

* Windows
* macOS
* Linux

Each has its own command terminal; the following section describes each.

### Windows — Command Prompt & PowerShell

The command prompt is a window that shows the current directory (Unix) or folder (Windows) and displays a blinking cursor for typing commands. For example, in Figure 1 the prompt shows `C:\WINDOWS>`, indicating you are in the `C:\Windows` directory. If you were in `C:\Program Files\Directory`, the prompt would display `C:\PROGRAM FILES\DIRECTORY>`.

In Windows there are two ways to open the command prompt: user mode or administrator mode.

Type a command and press Enter to run it. The next section lists useful commands and explains how to view all built-in command prompt commands.

* * *

Windows has two main terminals:

* **Command Prompt (**`cmd.exe`) — The classic Windows terminal. It displays the current directory as the prompt (e.g., `C:\WINDOWS>`). You can launch it in **user mode** or **administrator mode** (right-click → "Run as administrator"). This is where you'd run `iaarc.exe` or `iaadmin.exe` for ImgArchive.
* **PowerShell** — A more powerful, modern shell built on .NET. It supports scripting, piping objects (not just text), and is preferred for automation. Also available in administrator mode.

To open: press `Win + R`, type `cmd` or `powershell`, and press Enter. Or search "Command Prompt" / "PowerShell" in the Start menu.

* * *

### macOS — Terminal (Bash / Zsh)

The Mac uses a graphical interface but is built on BSD Unix, so under the hood it behaves like other Unix systems such as Linux. Much of macOS can be driven from the command line if you are familiar with Linux.

macOS is built on BSD Unix, so its terminal provides a full Unix shell. Since macOS Catalina (10.15) the default shell is **Zsh**; earlier versions used **Bash**.

* Open via: **Applications → Utilities → Terminal**, or Spotlight (`Cmd + Space`) → type "Terminal"
* The prompt typically shows your username and current directory, e.g., `iain@MacBook ~ %`
* Commands like `iaarc` and `iaadmin` (without `.exe`) run here directly
* macOS users familiar with Linux will find the commands largely identical — tools like `ls`, `cp`, `mv`, `grep` all work the same way

* * *

### Linux — Terminal (Bash / Zsh / others)

Linux is the most terminal-native of the three. The default shell is usually **Bash**, though distributions vary.

* Open via: keyboard shortcut (often `Ctrl + Alt + T`), or search for "Terminal" in the application menu
* The prompt typically shows `username@hostname:~$`
* Same `iaarc` and `iaadmin` commands work here as on macOS
* Linux offers the widest range of shell options: Bash, Zsh, Fish, sh, and more

* * *

### Key Differences at a Glance

| Feature | Windows (cmd) | Windows (PowerShell) | macOS | Linux |
| --- | --- | --- | --- | --- |
| Default shell | cmd.exe | PowerShell | Zsh | Bash |
| Path separator | `\` (backslash) | `\` or `/` | `/` (forward slash) | `/` (forward slash) |
| ImgArchive command | `iaarc.exe` | `iaarc.exe` | `iaarc` | `iaarc` |
| Admin mode | Run as Administrator | Run as Administrator | `sudo` prefix | `sudo` prefix |
| Scripting | `.bat` / `.cmd` | `.ps1` | `.sh` | `.sh` |

The path syntax difference is the most important one for ImgArchive — on Windows you use backslashes (e.g., `C:\MyPictures`), while on Mac and Linux you use forward slashes (e.g., `/Users/iain/Pictures`).

# **Why does ImgArchive run from the command line.**

ImgArchive uses simple command‑line tools accessible in the same basic way across operating systems. The core feature runs with the command iaarc.exe (Windows) or iaarc (macOS/Linux). Archive administration uses iaadmin.exe (Windows) or iaadmin (macOS/Linux).

**graphical user interfaces**

Wrapper applications with graphical user interfaces can call these commands. The command-line arguments are simple for other applications to use and will rarely change. While GUIs come and go, command-line interfaces remain.