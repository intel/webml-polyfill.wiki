# Supported Platform

Platform  | Version  | Note  | Platform  | Version  | Note 
-------- | -------- | -------- | -------- | -------- | -------- 
Windows | 10.xxxx/Insider Preview |  | Linux Ubuntu | 16.04 | 
macOS |  10.13/10.14 | |  Android | 8.1.0+ | 

# Note
The [Chromium Command Line](https://github.com/intel/webml-polyfill/wiki/Proposed-Chromium-Switches-for-Backends) are required for enabling specific WebNN backends when run with WebNN API enabled Chromium binaries.

# How to Run

## Windows

### Backend Mapping

| Chromium Command Line| FAST_SINGLE_ANSWER | SUSTAINED_SPEED | LOW_POWER |
| ------------------------------ | ------------- | ------------- | ------------- |
| w/o | DNNL| clDNN |  |

### Prerequisites
Install and update graphic driver (Intel Graphic Driver) for clDNN

### Steps
1. Unzip the Chromium binary chrome-win32.zip for Windows
2. Open cmd.exe and go to Chrome-bin folder
3. Run Chromium: 

   `chrome.exe --no-sandbox`

4. Visit [webml-polyfill/examples](https://intel.github.io/webml-polyfill/examples/) and select examples (e.g. Image Classification)
5. Select `Backend` (e.g. `SUSTAINED_SPEED` == clDNN backend), and then select `Model` (e.g. MobileNet v1)

## Windows with DirectML backend 
### Backend Mapping

| Chromium Command Line  | FAST_SINGLE_ANSWER | SUSTAINED_SPEED | LOW_POWER |
| ------------------------------ | ------------- | ------------- | ------------- |
| --use-dml | | DirectML|  |

### Prerequisites
Install [ Windows Insider Preview](https://insider.windows.com/en-us/)
### Steps
Run Chromium:  

   `chrome.exe --no-sandbox --use-dml`

and select `SUSTAINED_SPEED` backend

## Windows with Inference Engine backends
### Backend Mapping
| Chromium Command Line | FAST_SINGLE_ANSWER | SUSTAINED_SPEED | ULTRA_LOW_POWER |
| ------------------------------ | ------------- | ------------- | ------------- |
| --use-inference-engine | IE-MKLDNN | IE-clDNN |  IE-GNA |

### Prerequisites
Install [Openvino 2020.3 LTS](https://software.intel.com/content/www/us/en/develop/articles/openvino-2020-3-lts-relnotes.html) version following [the steps](https://docs.openvinotoolkit.org/2020.3/_docs_install_guides_installing_openvino_windows.html) and [set the environment variables](https://docs.openvinotoolkit.org/2020.3/_docs_install_guides_installing_openvino_windows.html#set-the-environment-variables).

### Steps

Run Chromium: 

   `chrome.exe --no-sandbox --use-inference-engine`

and select `SUSTAINED_SPEED` or `FAST_SINGLE_ANSWER` or `ULTRA_LOW_POWER`

## Linux
### Backend Mapping
| Chromium Command Line | FAST_SINGLE_ANSWER | SUSTAINED_SPEED | LOW_POWER |
| ------------------------------ | ------------- | ------------- | ------------- |
| w/o --use-inference-engine | DNNL| clDNN |  |

### Prerequisites
   Please follow the [steps of OpenVINO](https://github.com/intel/webml-polyfill/wiki/Steps-of-installing-OpenVINO-for-chromium-ml-on-Linux) to install the dependencies and driver 

### Steps
1. Install the Chromium binary chromium-browser-unstable_xx.x.xxxx.x-x_amd64.deb for Linux Ubuntu:

   `sudo dpkg -i chromium-browser-unstable_xx.x.xxxx.x-x_amd64.deb`

2. Run Chromium:

   `/usr/bin/chromium-browser-unstable --no-sandbox`


3. Visit [webml-polyfill/examples](https://intel.github.io/webml-polyfill/examples/) and select examples (e.g. Image Classification)
4. Select `Backend` (e.g. `SUSTAINED_SPEED` == clDNN backend), and then select `Model` (e.g. MobileNet v1)

## Linux with Inference Engine backends
### Backend Mapping
| Chromium Command Line | FAST_SINGLE_ANSWER | SUSTAINED_SPEED | LOW_POWER | ULTRA_LOW_POWER |
| ------------------------------ | ------------- | ------------- | ------------- | ------------- |
| --use-inference-engine | IE-MKLDNN | IE-clDNN |  IE-MYRIAD | IE-GNA |

### Prerequisites
   1. Please follow the [How-to-Install-the-Graphics-Driver-for-OpenCL-on-Linux-to-Run-WebNN-clDNN-Backend](https://github.com/intel/webml-polyfill/wiki/How-to-Install-the-Graphics-Driver-for-OpenCL-on-Linux-to-Run-WebNN-clDNN-Backend) to install the dependencies and driver.
   2. Install [Openvino 2020.3 LTS](https://software.intel.com/content/www/us/en/develop/articles/openvino-2020-3-lts-relnotes.html) version following [the steps](https://docs.openvinotoolkit.org/2020.3/_docs_install_guides_installing_openvino_linux.html) and [set the environment variables](https://docs.openvinotoolkit.org/2020.3/_docs_install_guides_installing_openvino_linux.html#set-the-environment-variables).

### Steps

Run Chromium: 

   `/usr/bin/chromium-browser-unstable --no-sandbox --use-inference-engine`

and select `SUSTAINED_SPEED` or `FAST_SINGLE_ANSWER` or `LOW_POWER` or `ULTRA_LOW_POWER`

_Note: IE-MYRIAD needs Intel® Neural Compute Stick 2_

## macOS
### Backend Mapping
| Chromium Command Line | FAST_SINGLE_ANSWER | SUSTAINED_SPEED | LOW_POWER |
| ------------------------------ | ------------- | ------------- | ------------- |
| w/o --use-mkldnn | BNNS | MPS |  |
### Steps
1. Unzip the Chromium binary chromium-mac.zip for macOS
2. Run Chromium:

    `./Chromium.app/Contents/MacOS/Chromium`

3. Visit [webml-polyfill/examples](https://intel.github.io/webml-polyfill/examples/) and select examples (e.g. Image Classification)
4. Select `Backend` (e.g. `SUSTAINED_SPEED` == MPS backend), and then select `Model` (e.g. MobileNet v1)

## macOS with MKLDNN backend
### Backend Mapping
| Chromium Command Line | FAST_SINGLE_ANSWER | SUSTAINED_SPEED | LOW_POWER |
| ------------------------------ | ------------- | ------------- | ------------- |
| --use-dnnl| DNNL|  |  |

### Steps
Run Chromium:

`./Chromium.app/Contents/MacOS/Chromium --no-sandbox --use-dnnl`

and select `FAST_SINGLE_ANSWER` backend

## Android
### Backend Mapping
| Chromium Command Line| FAST_SINGLE_ANSWER | SUSTAINED_SPEED | LOW_POWER |
| ------------------------------ | ------------- | ------------- | ------------- |
| w/o command line | NNAPI | NNAPI | NNAPI  |

### Steps
1. Install the Chromium binary ChromePublic.apk for Android:

   `adb install ChromePublic.apk`

2. Open Chromium app
3. Visit [webml-polyfill/examples](https://intel.github.io/webml-polyfill/examples/) and select examples (e.g. Image Classification)
4. Select `Backend` (e.g. `SUSTAINED_SPEED` == NNAPI backend), and then select `Model` (e.g. MobileNet v1)