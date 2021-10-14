To quickly deploy sarchile and use Arch Linux ASAP. There are a few steps to do:

Install Termux from F-Droid, not Google Play. You can install Termux from F-Droid without install F-Droid store: [Download APK file](https://f-droid.org/F-Droid.apk).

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