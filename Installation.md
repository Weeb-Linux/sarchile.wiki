To quickly deploy sarchile and use Arch Linux ASAP. There are a few steps to do:

Install Termux from F-Droid, not Google Play. You can download F-Droid store APK [here](https://f-droid.org/F-Droid.apk) or just grab Termux APK without install the F-Droid store [here (v0.117)](https://f-droid.org/repo/com.termux_117.apk).

Execute this command on Termux (optional, but recommended):
```
termux-setup-storage
```
Tap Allow if you're prompted to grant Termux access to Phone's internal storage.

Install curl package on Termux:
```
pkg install curl -y
```

Initialize system and install sarchile management script:
```
curl -Lso- https://git.io/JKJrl | bash
```

Start the sarchile installation:
```
smgr install
```

Alternatively, you can for sarchile to install 32bit version of ARM (tested with armv7 and arm8l) by append `--force32` flag:
```
smg install --force32
```