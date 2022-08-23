![Supplemental Image](<https://assets.ubuntu.com/v1/8dd99b80-ubuntu-logo14.png>)

## Original Documentation

Install WSL 2 (Old Method)
If you use an earlier version of Windows 10 you can still install WSL 2 (<https://devblogs.microsoft.com/commandline/wsl-2-support-is-coming-to-windows-10-versions-1903-and-1909/|Microsoft backported WSL 2 >to older versions of Windows 10 in <https://support.microsoft.com/en-us/help/4566116/windows-10-update-kb4566116|Windows Update KB4566116>) but the process isn’t quite as simple as in the 2004 update.
To install WSL 2 on Windows 10 (OS Build 1909 or 1903) you need to follow 4 steps:
1. *Enable WSL* *2*
2. *Enable ‘Virtual Machine Platform’* 
3. *Set WSL 2 as default*
4. *Install a Linux distro*
I walk through each step in turn below. I recommend using the _PowerShell_ app, which you need to run as an administrator. You can find _PowerShell_ in the Windows Start Menu.
Note: it is possible to install WSL 1 using a GUI too but it’s much faster to use the command line, and since WSL is a CLI tool it kinda makes sense too!

## Additional Info

Message Timestamp: 1661222835.255249

