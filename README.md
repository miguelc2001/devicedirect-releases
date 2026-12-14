# DeviceDirect

One lightweight Windows tray app for mouse, keyboard and headset settings, instead of separate software for each brand.

This repository only hosts the Windows installer. The source code is private.

## Download

**[Download the latest installer](https://github.com/miguelc2001/devicedirect-releases/releases/latest/download/DeviceDirect-setup.exe)** (Windows 10/11, x64)

Or see all versions on the [Releases page](https://github.com/miguelc2001/devicedirect-releases/releases).

## Installing

The installer isn't code-signed yet, so Windows SmartScreen may show "Windows protected your PC".
Click **More info**, then **Run anyway**.

It installs for your user only, without admin rights. The app checks for updates on launch (you can turn this off in
Settings) and only installs updates that pass a signature check.

## Features

- Batteries of your wireless devices in the tray, in one icon or one for each device, with low-battery alerts
- DPI and polling rate, keyboard lighting and key actuation, depending on the device
- Profiles for each game: applied when it starts, and your own settings come back when it closes

## Devices

This is an early version. Changing settings was tried on the Razer Viper V3 Pro, Logitech MX Master 3S (DPI) and MX Keys S
(backlight), and Wooting 80HE. The HyperX Cloud III Wireless only shows information. Other Logitech mice may work too; the
app warns you when nobody has tried a model yet.
