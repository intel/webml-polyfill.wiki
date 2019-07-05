# Supported Platform

Platform  | Version  | Note  | Platform  | Version  | Note 
-------- | -------- | -------- | -------- | -------- | -------- 
Windows | 10.xxxx/Insider Preview |  | Linux Ubuntu | 16.04 | 
macOS |  10.13/10.14 | |  Android | 8.1.0+ | 

# Note
Before running with WebNN binaries, please note that the [Chromium Command Line Switches](https://github.com/intel/webml-polyfill/wiki/Proposed-Chromium-Switches-for-Backends) are required for enabling specific WebNN backends.

# How to Run

## Windows

### Backend Mapping

| Chromium Command Line Switches | FAST_SINGLE_ANSWER | SUSTAINED_SPEED | LOW_POWER |
| ------------------------------ | ------------- | ------------- | ------------- |
| w/o --use-dml | MKLDNN | clDNN |  |

### Steps
1. Unzip the Chromium binary chrome-win32.zip for Windows
2. Open cmd.exe and go to Chrome-bin folder
3. Run Chromium: 

   `.\chrome.exe`

4. Visit [webml-polyfill/examples](https://intel.github.io/webml-polyfill/examples/) and select examples (e.g. Image Classification)
5. Select `Backend` (e.g. `SUSTAINED_SPEED` == clDNN backend), and then select `Model` (e.g. MobileNet v1)

## Windows with DirectML backend 
### Prerequisites
6. For DirectML backend on Windows, please install [ Windows Insider Preview](https://insider.windows.com/en-us/), and it needs append `--use-dml` to run Chromium:  

   `.\chrome.exe --use-dml`
   
    and select `SUSTAINED_SPEED` backend

## Linux
### Prerequisites
   Please follow the [steps of OpenVINO](https://github.com/intel/webml-polyfill/wiki/Steps-of-installing-OpenVINO-for-chromium-ml-on-Linux) to install the dependencies and driver 

### Steps
1. Install the Chromium binary chromium-browser-unstable_xx.x.xxxx.x-x_amd64.deb for Linux Ubuntu:

   `sudo dpkg -i chromium-browser-unstable_xx.x.xxxx.x-x_amd64.deb`

2. Run Chromium:

   `/usr/bin/chromium-browser-unstable --no-sandbox`


3. Visit [webml-polyfill/examples](https://intel.github.io/webml-polyfill/examples/) and select examples (e.g. Image Classification)
4. Select `Backend` (e.g. `SUSTAINED_SPEED` == clDNN backend), and then select `Model` (e.g. MobileNet v1)
5. For Inference Engine backends, run Chromium: 

   `/usr/bin/chromium-browser-unstable --no-sandbox --use-inference-engine`

   and select `SUSTAINED_SPEED` for `IE-clDNN` backned  or `FAST_SINGLE_ANSWER` for `IE-MKLDNN` backned

## macOS
1. Unzip the chromium binary chromium-mac.zip for macOS
2. Run Chromium:

    `./Chromium.app/Contents/MacOS/Chromium`

3. Visit [webml-polyfill/examples](https://intel.github.io/webml-polyfill/examples/) and select examples (e.g. Image Classification)
4. Select `Backend` (e.g. `SUSTAINED_SPEED` == MPS backend), and then select `Model` (e.g. MobileNet v1)
5. For MKLDNN on macOS, please follow the [steps](https://github.com/intel/webml-polyfill/wiki/Run-MKLDNN-on-MacOS) to add the environment variable, and run chromium:

    `./Chromium.app/Contents/MacOS/Chromium --use-mkldnn`

    and select `FAST_SINGLE_ANSWER` backend

## Android
1. Install the chromium binary ChromePublic.apk for Android:

   `adb install ChromePublic.apk`

2. Open Chromium app
3. Visit [webml-polyfill/examples](https://intel.github.io/webml-polyfill/examples/) and select examples (e.g. Image Classification)
4. Select `Backend` (e.g. `SUSTAINED_SPEED` == NNAPI backend), and then select `Model` (e.g. MobileNet v1)