If you are new to sarchile and wonder how it really works. Well sarchile is like WSL of Windows, where:
- proot and Termux is wsl.exe.
- sarchile is a distro running under WSL.
- Android and its kernel are Windows.

You should note some idea before going deeper (even sometimes, before using sarchile):
1. sarchile is based on idea of mounting Arch Linux image and call Android system to execute what's inside the image. So Arch Linux is **not** booted nor have an init system, thus you did not installed a full Arch Linux.
2. sarchile isn't an operating system, but a technique to make an operating system (in this case, Arch Linux) works on your phone without much hassle. We don't plan to make any distribution based on Arch Linux *because this world has been done with overnumerous amount of Linux distribution*.
3. sarchile can't harm your device in anyways. PRoot does not need any super user permission but rather "use ptrace() for hijacking system call arguments and return values to fake the visible file system layout or user/group IDs"[1]. However, it has a drawback of performance. Rest assured those myths could never happen:
    * Void your phone warranty.
    * Root your device (unless you managed a way to exploit the Android).
4. When using sarchile, these issues are natural because of phone design and cannot be fixed:
    * Battery will drain faster.
    * CPU is heated up than regular, but mostly won't higher than you play 3D Android games.
    * Your Android interface become stutter when you do heavy works with sarchile in background.
    * Phone storage will have a **very, very slightly** shorter lifespan.

Reference:
1. [Termux wiki - Proot](https://wiki.termux.com/wiki/PRoot)