# System requirements
* A 64-bit Intel machine with at least 8GB of RAM. More than 16GB is highly recommended.
* At least 100GB of free disk space.
* You must have Git and Python v2 installed already.

Most development is done on **Ubuntu**. Other distros may or may not work; see the [Linux instructions](https://chromium.googlesource.com/chromium/src/+/master/docs/linux_build_instructions.md) for some suggestions.

Building the Android client on Windows or Mac is **not** supported and doesn't work.

# Step-by-step guide
## 1. Install depot_tools
* Clone the _depot_tools_ repository:  
`$ git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git`

* Add depot_tools to the end of your PATH (you will probably want to put this in your _~/.bashrc_ or _~/.zshrc_). Assuming you cloned depot_tools to /path/to/depot_tools:  
`$ export PATH="$PATH:/path/to/depot_tools"`

* When cloning depot_tools to your home directory **do not** use ~ on PATH, otherwise `gclient runhooks` will fail to run. Rather, you should use either $HOME or the absolute path:  
`$ export PATH="$PATH:${HOME}/depot_tools"`

## 2. Get the code
* Create a chromium directory for the checkout and change to it (you can call this whatever you like and put it wherever you like, as long as the full path has no spaces):  
`$ mkdir chromium && cd chromium`

* Clone the chromium-src repository:  
`$ git clone https://github.com/otcshare/chromium-src.git`

* Create .gclient file and edit the file to contain the following arguments:  
`$ vim .gclient`  
`solutions = [`  
`  {`  
`    "url": "http://github.com/otcshare/chromium-src.git@webml",`  
`    "managed": False,`  
`    "name": "chromium-src",`  
`    "deps_file": ".DEPS.git",`  
`    "custom_deps": {},`  
`  },`  
`]`  
`target_os = [ 'android' ]`

## 3. Config the proxy (proxy needed only)
* Make sure the proxy settings is correct in terminal:  
`$ export http_proxy=http://proxy_addr:proxy_port`  
`$ export https_proxy=https://proxy_addr:proxy_port`

* Create .boto file and edit the file to contain the following arguments:  
`$ vim .boto`  
`[boto]`  
`proxy=http://proxy_addr`  
`proxy_port=proxy_port`

* Add .boto config to system enviroment:  
`$ export NO_AUTH_BOTO_CONFIG="/path/to/.boto"`

## 4. Get the new Android dependencies
* The remaining instructions assume you have switched to the chromium-src directory:  
`$ cd chromium-src`

* Then run gclient sync to pull the new Android dependencies:  
`$ gclient sync`

## 5. Install additional build dependencies
* Once you have checked out the code, run:  
`$ build/install-build-deps-android.sh`
  > to get all of the dependencies you need to build on Linux, plus all of the Android-specific dependencies (you need some of the regular Linux dependencies because an Android build includes a bunch of the Linux tools and utilities).

## 6. Run the hooks
* Once you've run install-build-deps at least once, you can now run the Chromium-specific hooks, which will download additional binaries and other things you might need:  
`$ gclient runhooks`
  > Optional: You can also [install API keys](https://www.chromium.org/developers/how-tos/api-keys) if you want your build to talk to some Google services, but this is not necessary for most development and testing purposes.

## 7. Setting up the build
* Chromium uses [Ninja](https://ninja-build.org/) as its main build tool along with a tool called [GN](https://gn.googlesource.com/gn/+/master/docs/quick_start.md) to generate .ninja files. You can create any number of build directories with different configurations. To create a build directory, run:  
`$ gn gen out/Default`

* To config the flags for WebNN, run gn args out/Default and edit the file to contain the following arguments:  
`$ gn args out/Default`  
`target_os = "android"`  
`target_cpu = "arm64"  # See "Figuring out target_cpu" below`  
`is_debug = false`  
`is_component_build = false`

## 8. Figuring out target_cpu
* The value of target_cpu determines what instruction set to use for native code. Given a device (or emulator), you can determine the correct instruction set with adb shell getprop ro.product.cpu.abi:

    getprop ro.product.cpu.abi output | target_cpu value |
    --------------------------------- | ---------------- |
    armeabi-v7a | arm |
    arm64-v8a | arm64 |
    x86_64 | x64 |
    x86 | x86 |

  > arm and x86 may optionally be used instead of arm64 and x64 for non-WebView targets. This is also allowed for Monochrome, but only when not set as WebView the provider.

## 9. Build Chromium
* Build Chromium with Ninja using the command:  
`$ autoninja -C out/Default chrome_public_apk`

  > You can get a list of all of the other build targets from GN by running gn ls out/Default from the command line. To compile one, pass the GN label to Ninja with no preceding “//” (so, for //chrome/test:unit_tests use autoninja -C out/Default chrome/test:unit_tests).