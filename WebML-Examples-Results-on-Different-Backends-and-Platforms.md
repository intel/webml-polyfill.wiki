* **WebML-Polyfill Commit**: [9a550b4](https://github.com/intel/webml-polyfill/commit/9a550b49bd43e92fd8fe5f0a331dd3c90a4aa9a2)
* **Chromium Nightly Build**: 8b58220



WebML   Examples | Mac-MPS | Mac-BNNS | Mac-WASM | Mac-WebGL | Android-NNAPI | Android-WASM | Android-WebGL | Linux-clDNN | Linux-WASM | Linux-WebGL | Windows-clDNN | Windows-WASM | Windows-WebGL
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Mobilenet   V1(TFlite) | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes
Mobilenet   V2(TFlite) | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes
Inception   V3(TFlite) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes
Inception   V4(TFlite) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | [#507](https://github.com/intel/webml-polyfill/issues/507) | Yes | Yes
Squeezenet(TFlite) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes
Incep.   Res. V2(TFlite) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | [#507](https://github.com/intel/webml-polyfill/issues/507) | Yes | Yes
SqueezeNet(Onnx) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes
Mobilenet v2(Onnx) | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes
ResNet50 v1(Onnx) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes
ResNet50 v2(Onnx) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes
Inception v2(Onnx) | [#471](https://github.com/intel/webml-polyfill/issues/471) | [#497](https://github.com/intel/webml-polyfill/issues/497) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes
DenseNet(Onnx) | [#471](https://github.com/intel/webml-polyfill/issues/471) | [#497](https://github.com/intel/webml-polyfill/issues/497) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | [#507](https://github.com/intel/webml-polyfill/issues/507) | Yes | Yes
SSD MobileNetV1(Tflite) | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes
SSD MobileNetV2(Tflite) | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes
SSDLite MobileNetV2(Tflite) | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes | [#518](https://github.com/intel/webml-polyfill/issues/518) | Yes | Yes | Yes | Yes | Yes | [#514](https://github.com/intel/webml-polyfill/issues/514)[1] | Yes | Yes
PoseNet | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes
DeepLab  513 | [#447](https://github.com/intel/webml-polyfill/issues/447) | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes | Yes(tested on   build 7af8045) | Yes | Yes | Yes | Yes | Yes | Yes[2] | Yes | Yes
DeepLab  513 Atrous | [#447](https://github.com/intel/webml-polyfill/issues/447) | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes | [#415](https://github.com/intel/webml-polyfill/issues/415) | [#415](https://github.com/intel/webml-polyfill/issues/415) | [#415](https://github.com/intel/webml-polyfill/issues/415) | Yes | Yes | Yes | Yes[2] | Yes | Yes
DeepLab  321 | [#447](https://github.com/intel/webml-polyfill/issues/447) | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes | Yes(tested on   build 7af8045) | Yes | Yes | Yes | Yes | Yes | Yes[2] | Yes | Yes
DeepLab  321 Atrous | [#447](https://github.com/intel/webml-polyfill/issues/447) | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes | [#415](https://github.com/intel/webml-polyfill/issues/415) | [#415](https://github.com/intel/webml-polyfill/issues/415) | [#415](https://github.com/intel/webml-polyfill/issues/415) | Yes | Yes | Yes | Yes[2] | Yes | Yes
DeepLab  224 | [#446](https://github.com/intel/webml-polyfill/issues/446) | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes | Yes(tested on   build 7af8045) | Yes | Yes | Yes | Yes | Yes | Yes[2] | Yes | Yes
DeepLab  224 Atrous | Yes[3] | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes | [#415](https://github.com/intel/webml-polyfill/issues/415) | [#415](https://github.com/intel/webml-polyfill/issues/415) | [#415](https://github.com/intel/webml-polyfill/issues/415) | Yes | Yes | Yes | Yes[2] | Yes | Yes


**Notes:**
* [1]: [#514](https://github.com/intel/webml-polyfill/issues/514), this issue only happens on Android 8.1.0, it works on Android 9.
* [2]: [#451](https://github.com/intel/webml-polyfill/issues/451), DeepLab issue on Windows, if want to test the DeepLab models on Windows, please refer to https://github.com/intel/webml-polyfill/issues/451#issuecomment-457086327
* [3]: DeepLab only supports on Mac 10.14

**Test Devices:**
* **Mac**: MacBook Pro 10.13.6 [CPU: i5-5257U @ 2.70GHZ, GPU: Intel Iris Craphics 6100, Memory: 8GB]
* **Mac**: MacBook Pro 10.14 [CPU: i5-5257U @ 2.70GHZ, GPU: Intel Iris Craphics 6100, Memory: 8GB]
* **Linux**: Dell XPS 13 [OS: Linux Ubuntu 16.04, CPU: intel i7-8550U, GPU: Intel UHD Craphics 620(Kabylake GT2), Memory: 16GB]
* **Android**: Google Pixel 2 [Android: 8.1.0, CPU: Qualcomm Snapdragon 835, GPU: Adreno 540]
* **Windows**: Dell XPS 13 [OS: Windows 10 Pro 1803, CPU:Intel i5-8250U, GPU: Intel UHD Craphics 620, Memory: 8GB]
