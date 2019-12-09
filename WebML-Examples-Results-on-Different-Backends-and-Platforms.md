# Test Environments
* **WebML-Polyfill Commit**: [678dcc1](https://github.com/intel/webml-polyfill/commit/678dcc116f2199b238d3437baaeae17376b8ef89)
* **Chromium Nightly Build**: [e7b9a67 (79.0.3917.0)](https://github.com/otcshare/chromium/commit/e7b9a67db6608d4358141193994194705dc95b0d)
* **Test Devices:**


Platform | Device Name | CPU | GPU | Memory
-- | -- | -- | -- | --
Windows 10 | Dell XPS 13 | Intel i5-8250U | Intel UHD Graphics   620(Driver: 26.20.100.7107) | 8GB
Linux Ubuntu   16.04 | Dell XPS 13 | Intel i7-8550U | Intel UHD Graphics   620 | 16GB
macOS 10.14.5 | MacBook Pro | Intel i5-8259U | Intel Iris Plus   Graphics 655 | 16GB
Android 9 | Google Pixel 3 | Qualcomm Snapdragon   845 | Qualcomm Adreno 630 | 4GB

# Example Results:
* [Windows](https://github.com/intel/webml-polyfill/wiki/WebML-Examples-Results-on-Different-Backends-and-Platforms#windows)
* [Linux](https://github.com/intel/webml-polyfill/wiki/WebML-Examples-Results-on-Different-Backends-and-Platforms#linux)
* [macOS](https://github.com/intel/webml-polyfill/wiki/WebML-Examples-Results-on-Different-Backends-and-Platforms#macos)
* [Android](https://github.com/intel/webml-polyfill/wiki/WebML-Examples-Results-on-Different-Backends-and-Platforms#android)

## Windows:

Image   Classification | clDNN | MKLDNN | DirectML | WASM | WebGL
-- | -- | -- | -- | -- | --
MobileNet   v1(TFLite) | Yes | Yes | Yes | Yes | Yes
MobileNet v1 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#832](https://github.com/intel/webml-polyfill/issues/832)     [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
MobileNet v2(TFLite) | Yes | Yes | Yes | Yes | Yes
MobileNet v2 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#832](https://github.com/intel/webml-polyfill/issues/832)     [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SqueezeNet(TFLite) | Yes | Yes | Yes | Yes | Yes
Inception v3(TFLite) | Yes | Yes | Yes | Yes | Yes
Inception v3 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#832](https://github.com/intel/webml-polyfill/issues/832)     [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
Inception v4(TFLite) | Yes | Yes | Yes | Yes | Yes
Inception v4 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#832](https://github.com/intel/webml-polyfill/issues/832)     [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
Inception Resnet v2(TFLite) | Yes | Yes | Yes | Yes | Yes
MobileNet v2(ONNX) | Yes | Yes | Yes | Yes | Yes
SqueezeNet(ONNX) | Yes | Yes | Yes | Yes | Yes
ResNet50 v1(ONNX) | Yes | Yes | Yes | Yes | Yes
ResNet50 v2(ONNX) | Yes | Yes | Yes | Yes | Yes
Inception v2(ONNX) | Yes | [#255](https://github.com/intel/mkl-dnn/issues/255) | Yes | Yes | Yes
DenseNet(ONNX) | Yes | [#255](https://github.com/intel/mkl-dnn/issues/255) | [#841](https://github.com/intel/webml-polyfill/issues/841) | Yes | Yes
SqueezeNet(OpenVINO) | Yes | [#866](https://github.com/intel/webml-polyfill/issues/866) | [#841](https://github.com/intel/webml-polyfill/issues/841) | Yes | Yes
MobileNet v1(OpenVINO) | Yes | Yes | Yes | Yes | Yes
MobileNet v2(OpenVINO) | Yes | Yes | Yes | Yes | Yes
ResNet50 v1(OpenVINO) | Yes | Yes | Yes | Yes | Yes
DenseNet 121(OpenVINO) | [#867](https://github.com/intel/webml-polyfill/issues/867) | [#255](https://github.com/intel/mkl-dnn/issues/255) | [#841](https://github.com/intel/webml-polyfill/issues/841) | Yes | Yes
Inception v2(OpenVINO) | Yes | Yes | Yes | Yes | Yes
Inception v4(OpenVINO) | Yes | Yes | Yes | Yes | Yes


Person/Object   Detection | clDNN | MKLDNN | DirectML | WASM | WebGL
-- | -- | -- | -- | -- | --
SSD   MobileNet v1(TFLite) | Yes | Yes | Yes | Yes | Yes
SSD MobileNet v1 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#832](https://github.com/intel/webml-polyfill/issues/832)     [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SSD MobileNet v2(TFLite) | Yes | Yes | Yes | Yes | Yes
SSD MobileNet v2 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#832](https://github.com/intel/webml-polyfill/issues/832)     [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SSDLite MobileNet v2(TFLite) | Yes | Yes | Yes | Yes | Yes
Tiny Yolo v2 COCO(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#630](https://github.com/intel/webml-polyfill/issues/630)     [#255](https://github.com/intel/mkl-dnn/issues/255) | [#842](https://github.com/intel/webml-polyfill/issues/842) | Yes | Yes
Tiny Yolo v2 VOC(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#630](https://github.com/intel/webml-polyfill/issues/630)     [#255](https://github.com/intel/mkl-dnn/issues/255) | [#842](https://github.com/intel/webml-polyfill/issues/842) | Yes | Yes


Semantic   Segmentation | clDNN | MKLDNN | DirectML | WASM | WebGL
-- | -- | -- | -- | -- | --
DeepLab  224 | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes | Yes
DeepLab  224 Atrous | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes | Yes
DeepLab  257 | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | [#837](https://github.com/intel/webml-polyfill/issues/837) | Yes | Yes
DeepLab  257 Atrous | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | [#837](https://github.com/intel/webml-polyfill/issues/837) | Yes | Yes
DeepLab  321 | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | [#837](https://github.com/intel/webml-polyfill/issues/837) | Yes | Yes
DeepLab  321 Atrous | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | [#837](https://github.com/intel/webml-polyfill/issues/837) | Yes | Yes
DeepLab  513 | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | [#837](https://github.com/intel/webml-polyfill/issues/837) | Yes | Yes
DeepLab  513 Atrous | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | [#837](https://github.com/intel/webml-polyfill/issues/837) | Yes | Yes


Skeleton   Detection | clDNN | MKLDNN | DirectML | WASM | WebGL
-- | -- | -- | -- | -- | --
PoseNet | Yes | Yes | Yes | Yes | Yes


Facial   Landmark Detection | clDNN | MKLDNN | DirectML | WASM | WebGL
-- | -- | -- | -- | -- | --
SSD MobileNet v1(TFLite) | [#800](https://github.com/intel/webml-polyfill/issues/800) | Yes | Yes | Yes | Yes
SSD MobileNet   v2(TFLite) | [#800](https://github.com/intel/webml-polyfill/issues/800) | Yes | Yes | Yes | Yes
SSDLite   MobileNet v2(TFLite) | [#800](https://github.com/intel/webml-polyfill/issues/800) | Yes | Yes | Yes | Yes
Tiny Yolo   v2(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#630](https://github.com/intel/webml-polyfill/issues/630)     [#255](https://github.com/intel/mkl-dnn/issues/255) | [#842](https://github.com/intel/webml-polyfill/issues/842) | Yes | Yes


Super   Resolution | clDNN | MKLDNN | DirectML | WASM | WebGL
-- | -- | -- | -- | -- | --
SRGAN 96x4 | [#639](https://github.com/intel/webml-polyfill/issues/639) | [#640](https://github.com/intel/webml-polyfill/issues/640) | [#843](https://github.com/intel/webml-polyfill/issues/843) | Yes | Yes
SRGAN 128x4 | [#639](https://github.com/intel/webml-polyfill/issues/639) | [#640](https://github.com/intel/webml-polyfill/issues/640) | [#843](https://github.com/intel/webml-polyfill/issues/843) | Yes | Yes


Emotion   Analysis | clDNN | MKLDNN | DirectML | WASM | WebGL
-- | -- | -- | -- | -- | --
SSD MobileNet v1(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#541](https://github.com/intel/webml-polyfill/issues/541) | [#835](https://github.com/intel/webml-polyfill/issues/835) | Yes | Yes
SSD MobileNet   v2(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#541](https://github.com/intel/webml-polyfill/issues/541) | [#835](https://github.com/intel/webml-polyfill/issues/835) | Yes | Yes
SSDLite   MobileNet v2(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#541](https://github.com/intel/webml-polyfill/issues/541) | [#835](https://github.com/intel/webml-polyfill/issues/835) | Yes | Yes
Tiny Yolo   v2(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#630](https://github.com/intel/webml-polyfill/issues/630)     [#255](https://github.com/intel/mkl-dnn/issues/255) | [#842](https://github.com/intel/webml-polyfill/issues/842) | Yes | Yes


Speech   Commands | clDNN | MKLDNN | DirectML | WASM | WebGL
-- | -- | -- | -- | -- | --
KWS CNN(TFLite) | [#936](https://github.com/intel/webml-polyfill/issues/936) | [#935](https://github.com/intel/webml-polyfill/issues/935) | [#939](https://github.com/intel/webml-polyfill/issues/939) | Yes | Yes




## Linux:


Image   Classification | clDNN | MKLDNN | IE-clDNN | IE-MKLDNN | WASM | WebGL
-- | -- | -- | -- | -- | -- | --
MobileNet   v1(TFLite) | Yes | Yes | Yes | Yes | Yes | Yes
MobileNet v1 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#851](https://github.com/intel/webml-polyfill/issues/851)     [#74](https://github.com/intel/webml-polyfill/issues/74) | [#851](https://github.com/intel/webml-polyfill/issues/851)     [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
MobileNet v2(TFLite) | Yes | Yes | Yes | Yes | Yes | Yes
MobileNet v2 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#851](https://github.com/intel/webml-polyfill/issues/851)     [#74](https://github.com/intel/webml-polyfill/issues/74) | [#851](https://github.com/intel/webml-polyfill/issues/851)     [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SqueezeNet(TFLite) | Yes | Yes | Yes | Yes | Yes | Yes
Inception v3(TFLite) | Yes | Yes | Yes | Yes | Yes | Yes
Inception v3 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#851](https://github.com/intel/webml-polyfill/issues/851)     [#74](https://github.com/intel/webml-polyfill/issues/74) | [#851](https://github.com/intel/webml-polyfill/issues/851)     [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
Inception v4(TFLite) | Yes | Yes | [#750](https://github.com/intel/webml-polyfill/issues/750) | [#861](https://github.com/intel/webml-polyfill/issues/861) | Yes | Yes
Inception v4 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#851](https://github.com/intel/webml-polyfill/issues/851)     [#74](https://github.com/intel/webml-polyfill/issues/74) | [#851](https://github.com/intel/webml-polyfill/issues/851)     [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
Inception Resnet v2(TFLite) | Yes | Yes | [#750](https://github.com/intel/webml-polyfill/issues/750) | [#861](https://github.com/intel/webml-polyfill/issues/861) | Yes | Yes
MobileNet v2(ONNX) | Yes | Yes | Yes | Yes | Yes | Yes
SqueezeNet(ONNX) | Yes | Yes | Yes | Yes | Yes | Yes
ResNet50 v1(ONNX) | Yes | Yes | [#750](https://github.com/intel/webml-polyfill/issues/750) | [#861](https://github.com/intel/webml-polyfill/issues/861) | Yes | Yes
ResNet50 v2(ONNX) | Yes | Yes | [#750](https://github.com/intel/webml-polyfill/issues/750) | [#861](https://github.com/intel/webml-polyfill/issues/861) | Yes | Yes
Inception v2(ONNX) | Yes | [#255](https://github.com/intel/mkl-dnn/issues/255) | [#751](https://github.com/intel/webml-polyfill/issues/751) | [#725](https://github.com/intel/webml-polyfill/issues/725) | Yes | Yes
DenseNet(ONNX) | Yes | [#255](https://github.com/intel/mkl-dnn/issues/255) | [#751](https://github.com/intel/webml-polyfill/issues/751) | [#725](https://github.com/intel/webml-polyfill/issues/725) | Yes | Yes
SqueezeNet(OpenVINO) | Yes | [#866](https://github.com/intel/webml-polyfill/issues/866) | Yes | Yes | Yes | Yes
MobileNet v1(OpenVINO) | Yes | Yes | Yes | Yes | Yes | Yes
MobileNet v2(OpenVINO) | Yes | Yes | Yes | Yes | Yes | Yes
ResNet50 v1(OpenVINO) | Yes | Yes | [#750](https://github.com/intel/webml-polyfill/issues/750) | [#861](https://github.com/intel/webml-polyfill/issues/861) | Yes | Yes
DenseNet 121(OpenVINO) | [#867](https://github.com/intel/webml-polyfill/issues/867) | [#255](https://github.com/intel/mkl-dnn/issues/255) | [#751](https://github.com/intel/webml-polyfill/issues/751) | [#725](https://github.com/intel/webml-polyfill/issues/725) | Yes | Yes
Inception v2(OpenVINO) | Yes | Yes | [#750](https://github.com/intel/webml-polyfill/issues/750) | Yes | Yes | Yes
Inception v4(OpenVINO) | Yes | Yes | [#750](https://github.com/intel/webml-polyfill/issues/750) | [#861](https://github.com/intel/webml-polyfill/issues/861) | Yes | Yes


Person/Object   Detection | clDNN | MKLDNN | IE-clDNN | IE-MKLDNN | WASM | WebGL
-- | -- | -- | -- | -- | -- | --
SSD   MobileNet v1(TFLite) | Yes | Yes | Yes | Yes | Yes | Yes
SSD MobileNet v1 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#851](https://github.com/intel/webml-polyfill/issues/851)     [#74](https://github.com/intel/webml-polyfill/issues/74) | [#851](https://github.com/intel/webml-polyfill/issues/851)     [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SSD MobileNet v2(TFLite) | Yes | Yes | Yes | Yes | Yes | Yes
SSD MobileNet v2 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#851](https://github.com/intel/webml-polyfill/issues/851)     [#74](https://github.com/intel/webml-polyfill/issues/74) | [#851](https://github.com/intel/webml-polyfill/issues/851)     [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SSDLite MobileNet v2(TFLite) | Yes | Yes | Yes | Yes | Yes | Yes
Tiny Yolo v2 COCO(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#630](https://github.com/intel/webml-polyfill/issues/630)     [#255](https://github.com/intel/mkl-dnn/issues/255) | [#751](https://github.com/intel/webml-polyfill/issues/751) | [#725](https://github.com/intel/webml-polyfill/issues/725) | Yes | Yes
Tiny Yolo v2 VOC(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#630](https://github.com/intel/webml-polyfill/issues/630)     [#255](https://github.com/intel/mkl-dnn/issues/255) | [#751](https://github.com/intel/webml-polyfill/issues/751) | [#725](https://github.com/intel/webml-polyfill/issues/725) | Yes | Yes


Semantic   Segmentation | clDNN | MKLDNN | IE-clDNN | IE-MKLDNN | WASM | WebGL
-- | -- | -- | -- | -- | -- | --
DeepLab  224 | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | [#754](https://github.com/intel/webml-polyfill/issues/754) | [#704](https://github.com/intel/webml-polyfill/issues/704) | Yes | Yes
DeepLab  224 Atrous | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | [#754](https://github.com/intel/webml-polyfill/issues/754) | [#704](https://github.com/intel/webml-polyfill/issues/704) | Yes | Yes
DeepLab  257 | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | [#754](https://github.com/intel/webml-polyfill/issues/754) | [#704](https://github.com/intel/webml-polyfill/issues/704) | Yes | Yes
DeepLab  257 Atrous | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | [#754](https://github.com/intel/webml-polyfill/issues/754) | [#704](https://github.com/intel/webml-polyfill/issues/704) | Yes | Yes
DeepLab  321 | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | [#754](https://github.com/intel/webml-polyfill/issues/754) | [#704](https://github.com/intel/webml-polyfill/issues/704) | Yes | Yes
DeepLab  321 Atrous | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | [#754](https://github.com/intel/webml-polyfill/issues/754) | [#704](https://github.com/intel/webml-polyfill/issues/704) | Yes | Yes
DeepLab  513 | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | [#754](https://github.com/intel/webml-polyfill/issues/754) | [#704](https://github.com/intel/webml-polyfill/issues/704) | Yes | Yes
DeepLab  513 Atrous | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | [#754](https://github.com/intel/webml-polyfill/issues/754) | [#704](https://github.com/intel/webml-polyfill/issues/704) | Yes | Yes


Skeleton   Detection | clDNN | MKLDNN | IE-clDNN | IE-MKLDNN | WASM | WebGL
-- | -- | -- | -- | -- | -- | --
PoseNet | Yes | Yes | Yes | Yes | Yes | Yes


Facial   Landmark Detection | clDNN | MKLDNN | IE-clDNN | IE-MKLDNN | WASM | WebGL
-- | -- | -- | -- | -- | -- | --
SSD MobileNet v1(TFLite) | [#800](https://github.com/intel/webml-polyfill/issues/800) | Yes | [#750](https://github.com/intel/webml-polyfill/issues/750) | [#727](https://github.com/intel/webml-polyfill/issues/727) | Yes | Yes
SSD MobileNet   v2(TFLite) | [#800](https://github.com/intel/webml-polyfill/issues/800) | Yes | [#750](https://github.com/intel/webml-polyfill/issues/750) | [#727](https://github.com/intel/webml-polyfill/issues/727) | Yes | Yes
SSDLite   MobileNet v2(TFLite) | [#800](https://github.com/intel/webml-polyfill/issues/800) | Yes | [#750](https://github.com/intel/webml-polyfill/issues/750) | [#727](https://github.com/intel/webml-polyfill/issues/727) | Yes | Yes
Tiny Yolo   v2(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#630](https://github.com/intel/webml-polyfill/issues/630)     [#255](https://github.com/intel/mkl-dnn/issues/255) | [#751](https://github.com/intel/webml-polyfill/issues/751) | [#725](https://github.com/intel/webml-polyfill/issues/725) | Yes | Yes


Super   Resolution | clDNN | MKLDNN | IE-clDNN | IE-MKLDNN | WASM | WebGL
-- | -- | -- | -- | -- | -- | --
SRGAN 96x4 | [#639](https://github.com/intel/webml-polyfill/issues/639) | [#640](https://github.com/intel/webml-polyfill/issues/640) | [#782](https://github.com/intel/webml-polyfill/issues/782) | [#783](https://github.com/intel/webml-polyfill/issues/783) | Yes | Yes
SRGAN 128x4 | [#639](https://github.com/intel/webml-polyfill/issues/639) | [#640](https://github.com/intel/webml-polyfill/issues/640) | [#782](https://github.com/intel/webml-polyfill/issues/782) | [#783](https://github.com/intel/webml-polyfill/issues/783) | Yes | Yes


Emotion   Analysis | clDNN | MKLDNN | IE-clDNN | IE-MKLDNN | WASM | WebGL
-- | -- | -- | -- | -- | -- | --
SSD MobileNet v1(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#541](https://github.com/intel/webml-polyfill/issues/541) | [#782](https://github.com/intel/webml-polyfill/issues/752) | [#783](https://github.com/intel/webml-polyfill/issues/736) | Yes | Yes
SSD MobileNet   v2(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#541](https://github.com/intel/webml-polyfill/issues/541) | [#782](https://github.com/intel/webml-polyfill/issues/752) | [#783](https://github.com/intel/webml-polyfill/issues/736) | Yes | Yes
SSDLite   MobileNet v2(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#541](https://github.com/intel/webml-polyfill/issues/541) | [#782](https://github.com/intel/webml-polyfill/issues/752) | [#783](https://github.com/intel/webml-polyfill/issues/736) | Yes | Yes
Tiny Yolo   v2(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#630](https://github.com/intel/webml-polyfill/issues/630)     [#255](https://github.com/intel/mkl-dnn/issues/255) | [#751](https://github.com/intel/webml-polyfill/issues/751) | [#725](https://github.com/intel/webml-polyfill/issues/725) | Yes | Yes


Speech   Commands | clDNN | MKLDNN | IE-clDNN | IE-MKLDNN | WASM | WebGL
-- | -- | -- | -- | -- | -- | --
KWS CNN(TFLite) | [#936](https://github.com/intel/webml-polyfill/issues/936) | [#935](https://github.com/intel/webml-polyfill/issues/935) | [#937](https://github.com/intel/webml-polyfill/issues/937) | [#937](https://github.com/intel/webml-polyfill/issues/937) | Yes | Yes





## macOS:


Image   Classification | MPS | BNNS | MKLDNN | WASM | WebGL
-- | -- | -- | -- | -- | --
MobileNet   v1(TFLite) | [#997](https://github.com/intel/webml-polyfill/issues/997) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | Yes | Yes | Yes
MobileNet v1 Quant(TFLite) | [#997](https://github.com/intel/webml-polyfill/issues/997) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
MobileNet v2(TFLite) | [#997](https://github.com/intel/webml-polyfill/issues/997) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | Yes | Yes | Yes
MobileNet v2 Quant(TFLite) | [#997](https://github.com/intel/webml-polyfill/issues/997) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SqueezeNet(TFLite) | [#997](https://github.com/intel/webml-polyfill/issues/997) | Yes | Yes | Yes | Yes
Inception v3(TFLite) | [#997](https://github.com/intel/webml-polyfill/issues/997) | Yes | Yes | Yes | Yes
Inception v3 Quant(TFLite) | [#997](https://github.com/intel/webml-polyfill/issues/997) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
Inception v4(TFLite) | Yes | Yes | Yes | Yes | Yes
Inception v4 Quant(TFLite) | [#997](https://github.com/intel/webml-polyfill/issues/997) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
Inception Resnet v2(TFLite) | Yes | Yes | Yes | Yes | Yes
MobileNet v2(ONNX) | [#997](https://github.com/intel/webml-polyfill/issues/997) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | Yes | Yes | Yes
SqueezeNet(ONNX) | [#997](https://github.com/intel/webml-polyfill/issues/997) | Yes | Yes | Yes | Yes
ResNet50 v1(ONNX) | [#997](https://github.com/intel/webml-polyfill/issues/997) | Yes | Yes | Yes | Yes
ResNet50 v2(ONNX) | [#997](https://github.com/intel/webml-polyfill/issues/997) | Yes | Yes | Yes | Yes
Inception v2(ONNX) | [#997](https://github.com/intel/webml-polyfill/issues/997) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | [#255](https://github.com/intel/mkl-dnn/issues/255) | Yes | Yes
DenseNet(ONNX) | [#471](https://github.com/intel/webml-polyfill/issues/471) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | [#255](https://github.com/intel/mkl-dnn/issues/255) | Yes | Yes
SqueezeNet(OpenVINO) | Yes | Yes | [#866](https://github.com/intel/webml-polyfill/issues/866) | Yes | Yes
MobileNet v1(OpenVINO) | [#997](https://github.com/intel/webml-polyfill/issues/997) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | Yes | Yes | Yes
MobileNet v2(OpenVINO) | [#997](https://github.com/intel/webml-polyfill/issues/997) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | Yes | Yes | Yes
ResNet50 v1(OpenVINO) | Yes | Yes | Yes | Yes | Yes
DenseNet 121(OpenVINO) | [#471](https://github.com/intel/webml-polyfill/issues/471) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | [#255](https://github.com/intel/mkl-dnn/issues/255) | Yes | Yes
Inception v2(OpenVINO) | Yes | Yes | Yes | Yes | Yes
Inception v4(OpenVINO) | Yes | Yes | Yes | Yes | Yes


Person/Object   Detection | MPS | BNNS | MKLDNN | WASM | WebGL
-- | -- | -- | -- | -- | --
SSD   MobileNet v1(TFLite) | Yes | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | Yes | Yes | Yes
SSD MobileNet v1 Quant(TFLite) | [#997](https://github.com/intel/webml-polyfill/issues/997) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SSD MobileNet v2(TFLite) | Yes | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | Yes | Yes | Yes
SSD MobileNet v2 Quant(TFLite) | [#997](https://github.com/intel/webml-polyfill/issues/997) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SSDLite MobileNet v2(TFLite) | Yes | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | Yes | Yes | Yes
Tiny Yolo v2 COCO(TFLite) | [#627](https://github.com/intel/webml-polyfill/issues/627) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | [#630](https://github.com/intel/webml-polyfill/issues/630)     [#255](https://github.com/intel/mkl-dnn/issues/255) | Yes | Yes
Tiny Yolo v2 VOC(TFLite) | [#627](https://github.com/intel/webml-polyfill/issues/627) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | [#630](https://github.com/intel/webml-polyfill/issues/630)     [#255](https://github.com/intel/mkl-dnn/issues/255) | Yes | Yes


Semantic   Segmentation | MPS | BNNS | MKLDNN | WASM | WebGL
-- | -- | -- | -- | -- | --
DeepLab  224 | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  224 Atrous | [#998](https://github.com/intel/webml-polyfill/issues/998) | [#368](https://github.com/intel/webml-polyfill/issues/368) | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  257 | [#447](https://github.com/intel/webml-polyfill/issues/447) | [#368](https://github.com/intel/webml-polyfill/issues/368) | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  257 Atrous | [#447](https://github.com/intel/webml-polyfill/issues/447) | [#368](https://github.com/intel/webml-polyfill/issues/368) | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  321 | [#447](https://github.com/intel/webml-polyfill/issues/447) | [#368](https://github.com/intel/webml-polyfill/issues/368) | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  321 Atrous | [#447](https://github.com/intel/webml-polyfill/issues/447) | [#368](https://github.com/intel/webml-polyfill/issues/368) | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  513 | [#447](https://github.com/intel/webml-polyfill/issues/447) | [#368](https://github.com/intel/webml-polyfill/issues/368) | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  513 Atrous | [#447](https://github.com/intel/webml-polyfill/issues/447) | [#368](https://github.com/intel/webml-polyfill/issues/368) | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes


Skeleton   Detection | MPS | BNNS | MKLDNN | WASM | WebGL
-- | -- | -- | -- | -- | --
PoseNet | Yes | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | Yes | Yes | Yes


Facial   Landmark Detection | MPS | BNNS | MKLDNN | WASM | WebGL
-- | -- | -- | -- | -- | --
SSD MobileNet v1(TFLite) | [#969](https://github.com/intel/webml-polyfill/issues/969) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | Yes | Yes | Yes
SSD MobileNet   v2(TFLite) | [#969](https://github.com/intel/webml-polyfill/issues/969) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | Yes | Yes | Yes
SSDLite   MobileNet v2(TFLite) | [#969](https://github.com/intel/webml-polyfill/issues/969) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | Yes | Yes | Yes
Tiny Yolo   v2(TFLite) | [#627](https://github.com/intel/webml-polyfill/issues/627) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | [#630](https://github.com/intel/webml-polyfill/issues/630)     [#255](https://github.com/intel/mkl-dnn/issues/255) | Yes | Yes


Super   Resolution | MPS | BNNS | MKLDNN | WASM | WebGL
-- | -- | -- | -- | -- | --
SRGAN 96x4 | [#637](https://github.com/intel/webml-polyfill/issues/637) | [#638](https://github.com/intel/webml-polyfill/issues/638) | [#640](https://github.com/intel/webml-polyfill/issues/640) | Yes | Yes
SRGAN 128x4 | [#637](https://github.com/intel/webml-polyfill/issues/637) | [#638](https://github.com/intel/webml-polyfill/issues/638) | [#640](https://github.com/intel/webml-polyfill/issues/640) | Yes | Yes


Emotion   Analysis | MPS | BNNS | MKLDNN | WASM | WebGL
-- | -- | -- | -- | -- | --
SSD MobileNet v1(TFLite) | [#627](https://github.com/intel/webml-polyfill/issues/627) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | [#541](https://github.com/intel/webml-polyfill/issues/541) | Yes | Yes
SSD MobileNet   v2(TFLite) | [#627](https://github.com/intel/webml-polyfill/issues/627) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | [#541](https://github.com/intel/webml-polyfill/issues/541) | Yes | Yes
SSDLite   MobileNet v2(TFLite) | [#627](https://github.com/intel/webml-polyfill/issues/627) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | [#541](https://github.com/intel/webml-polyfill/issues/541) | Yes | Yes
Tiny Yolo   v2(TFLite) | [#627](https://github.com/intel/webml-polyfill/issues/627) | [#1000](https://github.com/intel/webml-polyfill/issues/1000) | [#630](https://github.com/intel/webml-polyfill/issues/630)     [#255](https://github.com/intel/mkl-dnn/issues/255) | Yes | Yes


Speech   Commands | MPS | BNNS | MKLDNN | WASM | WebGL
-- | -- | -- | -- | -- | --
KWS CNN(TFLite) | [#997](https://github.com/intel/webml-polyfill/issues/997) | [#941](https://github.com/intel/webml-polyfill/issues/941) | [#935](https://github.com/intel/webml-polyfill/issues/935) | Yes | Yes



## Android:


Image   Classification | NNAPI | WASM | WebGL
-- | -- | -- | --
MobileNet   v1(TFLite) | Yes | Yes | Yes
MobileNet v1 Quant(TFLite) | Yes | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
MobileNet v2(TFLite) | Yes | Yes | Yes
MobileNet v2 Quant(TFLite) | Yes | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SqueezeNet(TFLite) | Yes | Yes | Yes
Inception v3(TFLite) | Yes | Yes | Yes
Inception v3 Quant(TFLite) | [#798](https://github.com/intel/webml-polyfill/issues/798) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
Inception v4(TFLite) | Yes | Yes | Yes
Inception v4 Quant(TFLite) | [#798](https://github.com/intel/webml-polyfill/issues/798) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
Inception Resnet v2(TFLite) | Yes | Yes | Yes
MobileNet v2(ONNX) | Yes | Yes | Yes
SqueezeNet(ONNX) | Yes | Yes | Yes
ResNet50 v1(ONNX) | Yes | Yes | Yes
ResNet50 v2(ONNX) | Yes | Yes | Yes
Inception v2(ONNX) | Yes | Yes | Yes
DenseNet(ONNX) | Yes | Yes | Yes
SqueezeNet(OpenVINO) | Yes | Yes | Yes
MobileNet v1(OpenVINO) | Yes | Yes | Yes
MobileNet v2(OpenVINO) | Yes | Yes | Yes
ResNet50 v1(OpenVINO) | Yes | Yes | Yes
DenseNet 121(OpenVINO) | Yes | Yes | Yes
Inception v2(OpenVINO) | Yes | Yes | Yes
Inception v4(OpenVINO) | Yes | Yes | Yes


Person/Object   Detection | NNAPI | WASM | WebGL
-- | -- | -- | --
SSD   MobileNet v1(TFLite) | Yes | Yes | Yes
SSD MobileNet v1 Quant(TFLite) | Yes | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SSD MobileNet v2(TFLite) | Yes | Yes | Yes
SSD MobileNet v2 Quant(TFLite) | Yes | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SSDLite MobileNet v2(TFLite) | Yes | Yes | Yes
Tiny Yolo v2 COCO(TFLite) | [#631](https://github.com/intel/webml-polyfill/issues/631) | Yes | Yes
Tiny Yolo v2 VOC(TFLite) | [#631](https://github.com/intel/webml-polyfill/issues/631) | Yes | Yes


Semantic   Segmentation | NNAPI | WASM | WebGL
-- | -- | -- | --
DeepLab  224 | Yes | Yes | Yes
DeepLab  224 Atrous | [#415](https://github.com/intel/webml-polyfill/issues/415) | Yes | Yes
DeepLab  257 | Yes | Yes | Yes
DeepLab  257 Atrous | [#415](https://github.com/intel/webml-polyfill/issues/415) | Yes | Yes
DeepLab  321 | Yes | Yes | Yes
DeepLab  321 Atrous | [#415](https://github.com/intel/webml-polyfill/issues/415) | Yes | Yes
DeepLab  513 | Yes | Yes | Yes
DeepLab  513 Atrous | [#415](https://github.com/intel/webml-polyfill/issues/415) | Yes | Yes


Skeleton   Detection | NNAPI | WASM | WebGL
-- | -- | -- | --
PoseNet(without   atrous) | Yes | Yes | Yes


Facial   Landmark Detection | NNAPI | WASM | WebGL
-- | -- | -- | --
SSD MobileNet v1(TFLite) | Yes | Yes | Yes
SSD MobileNet   v2(TFLite) | Yes | Yes | Yes
SSDLite   MobileNet v2(TFLite) | Yes | Yes | Yes
Tiny Yolo   v2(TFLite) | [#631](https://github.com/intel/webml-polyfill/issues/631) | Yes | Yes


Super   Resolution | NNAPI | WASM | WebGL
-- | -- | -- | --
SRGAN 96x4 | Yes | Yes | Yes
SRGAN 128x4 | Yes | Yes | Yes


Emotion   Analysis | NNAPI | WASM | WebGL
-- | -- | -- | --
SSD MobileNet v1(TFLite) | [#631](https://github.com/intel/webml-polyfill/issues/631) | Yes | Yes
SSD MobileNet   v2(TFLite) | [#631](https://github.com/intel/webml-polyfill/issues/631) | Yes | Yes
SSDLite   MobileNet v2(TFLite) | [#631](https://github.com/intel/webml-polyfill/issues/631) | Yes | Yes
Tiny Yolo   v2(TFLite) | [#631](https://github.com/intel/webml-polyfill/issues/631) | Yes | Yes


Speech   Commands | NNAPI | WASM | WebGL
-- | -- | -- | --
KWS CNN(TFLite) | Yes | Yes | Yes




**Notes for Android:**
* [1]: The large size model may not work on Android WASM due to [#441](https://github.com/intel/webml-polyfill/issues/441), restarting the browser or rebooting the device may resolve this issue. 
* [2]: Android NNAPI only supports PoseNet without atrous.


