# Supported Platform

Platform  | Version  | Note  | Platform  | Version  | Note 
-------- | -------- | -------- | -------- | -------- | -------- 
Windows | 10.xxxx |  | Linux Ubuntu | 16.04 | 
macOS |  10.13/10.14 | |  Android | 8.1.0+ | 

# Note
Before running with WebNN binaries, please note that the [Chromium Command Line Switches](https://github.com/intel/webml-polyfill/wiki/Proposed-Chromium-Switches-for-Backends) are required for enabling specific WebNN backends.

# How to Run

## Windows
1. Unzip the Chromium binary chrome-win32.zip you got for Windows
2. Open cmd.exe and go to the Chrome-bin folder
3. Run Chromium: 

   `.\chrome.exe`

4. Visit https://intel.github.io/webml-polyfill/examples/
5. Select one example(e.g. Image Classification)
6. Select one WebNN backend in _Backend_ field(e.g. SUSTAINED_SPEED, it means clDNN backend), and then select one model(e.g. MobileNet v1)

## Linux
1. Install the Chromium binary chromium-browser-unstable_xx.x.xxxx.x-x_amd64.deb for Linux Ubuntu:

   `sudo dpkg -i chromium-browser-unstable_xx.x.xxxx.x-x_amd64.deb`

2. Run Chromium:

   `/usr/bin/chromium-browser-unstable --no-sandbox`

3. Visit https://intel.github.io/webml-polyfill/examples/
4. Select one example(e.g. Image Classification)
5. Select one WebNN backend in _Backend_ field(e.g. SUSTAINED_SPEED, it means clDNN backend), and then select one model(e.g. MobileNet v1)

## macOS
1. Unzip the chromium binary chromium-mac.zip you got for macOS
2. Run Chromium:

    `./Chromium.app/Contents/MacOS/Chromium`

3. Visit https://intel.github.io/webml-polyfill/examples/
4. Select one example(e.g. Image Classification)
5. Select one WebNN backend in _Backend_ field(e.g. SUSTAINED_SPEED, it means MPS backend), and then select one model(e.g. MobileNet v1)

## Android
1. Install the chromium binary ChromePublic.apk you got for Android:

   `adb install ChromePublic.apk`

2. Open Chromium app, and visit https://intel.github.io/webml-polyfill/examples/
3. Select one example(e.g. Image Classification)
4. Select one WebNN backend in _Backend_ field(e.g. SUSTAINED_SPEED, it means NNAPI backend), and then select one model(e.g. MobileNet v1) 