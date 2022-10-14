# GPU fix 15" MacBook Pro 2011

## **1. Reset SMC**

Turn the computer on, unplug everything except power and hold for 5 seconds:

```bash
Shift + Ctrl + Option + Power button
```

The computer will turn off as soon as this key combination is pressed.

## **2. Reset NVRAM**

With the computer off, press the power button and immediately hold down the option + command + p + r keys at the same time. Keep holding them until you have heard the startup chime three times.

```bash
Option + Command + r + p
```

## **3. Disable SIP**

>Step 3 is only required when the MacBook has El Capitan, Sierra or High Sierra installed.

### 3.1 Boot into Recovery Mode

With the computer off, press the power button and immediately hold down the Command + r keys at the same time. Keep holding them until you see a spinning globe or Apple logo.

```bash
Command + r
```

### 3.2 Select WiFi network

You might have to select your Wi-Fi network and fill in the password when a dropdown appears.

### 3.3 Select language

Select your language and click the arrow button.

### 3.4 Open Terminal

> Utilities (in menu bar) > Terminal

### 3.5 Disable SIP

Disable SIP by typing the following command and pressing enter:

```bash
csrutil disable
```

Wait for the command to finish.

### 3.6 Reboot

Reboot the computer by typing the following command and pressing enter:

```bash
reboot
```

## **4. Disable Discrete GPU**

### 4.1 Start into Single User-mode

With the computer off, press the power button and immediately hold down the Command + s key at the same time. Keep holding them until you see white text on a black background.

```bash
Command + s
```

### 4.2 Disable Discrete GPU

Type the following command and press enter:

```bash
nvram fa4ce28d-b62f-4c99-9cc3-6815686e30f9:gpu-power-prefs=%01%00%00%00
```

### 4.3 Reboot

Reboot the computer by typing the following command and pressing enter:

```bash
reboot
```

## **5. Move GPU kext file**

### 5.1 Boot into Single User-mode

With the computer off, press the power button and immediately hold down the Command + s key at the same time. Keep holding them until you see white text on a black background.

```bash
Command + s
```

### 5.2 Mount the root partition

Type the following command and press enter:

```bash
/sbin/mount -uw /
```

### 5.3 Make a kext-backup directory

Type the following command and press enter:

```bash
mkdir -p /System/Library/Extensions-off
```

### 5.4 Move kext file to the kext-backup directory

Type the following command and press enter:

```bash
mv /System/Library/Extensions/AMDRadeonX3000.kext  /System/Library/Extensions-off/
```

### 5.5 Inform the system to update its kextcache

Type the following command and press enter:

```bash
touch /System/Library/Extensions/
```

### 5.6 Reboot

Reboot the computer by typing the following command and pressing enter:

```bash
reboot
```
