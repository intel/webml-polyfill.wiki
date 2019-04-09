* **WebML-Polyfill Commit**: [0314052](https://github.com/intel/webml-polyfill/commit/031405227a2cee2264aa08fa10a2c086c93cd9be)
* **Chromium Nightly Build**: c623981
* **Test Devices:**
  * **Mac OS 10.13.6**: Device Name: MacBook Pro 10.13.6, CPU: i5-5257U @ 2.70GHZ, GPU: Intel Iris Graphics 6100, Memory: 8GB
  * **Linux Ubuntu 16.04**: Device Name: Dell XPS 13, CPU: Intel i7-8550U, GPU: Intel UHD Graphics 620(Kabylake GT2), Memory: 16GB
  * **Windows 10**: Device Name: Dell XPS 13, CPU:Intel i5-8250U, GPU: Intel UHD Graphics 620, GPU Driver Version: 25.20.100.6471, Memory: 8GB
  * **Android 9**: Device Name: Google Pixel 2 XL, CPU: Qualcomm Snapdragon 835, GPU: Qualcomm Adreno 540, Memory: 4GB

## macOS:

Image Classification | MPS | BNNS | WASM | WebGL
-- | -- | -- | -- | --
MobileNet   v1(TFLite) | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes
MobileNet v1 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
MobileNet v2(TFLite) | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes
MobileNet v2 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SqueezeNet(TFLite) | Yes | Yes | Yes | Yes
Inception v3(TFLite) | Yes | Yes | Yes | Yes
Inception v4(TFLite) | Yes | Yes | Yes | Yes
Inception Resnet v2(TFLite) | Yes | Yes | Yes | Yes
MobileNet v2(ONNX) | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes
SqueezeNet(ONNX) | Yes | Yes | Yes | Yes
ResNet50 v1(ONNX) | Yes | Yes | Yes | Yes
ResNet50 v2(ONNX) | Yes | Yes | Yes | Yes
Inception v2(ONNX) | [#471](https://github.com/intel/webml-polyfill/issues/471) | [#497](https://github.com/intel/webml-polyfill/issues/497) | Yes | Yes
DenseNet(ONNX) | [#471](https://github.com/intel/webml-polyfill/issues/471) | [#497](https://github.com/intel/webml-polyfill/issues/497) | Yes | Yes

Object Detection | MPS | BNNS | WASM | WebGL
-- | -- | -- | -- | --
SSD MobileNet v1(TFLite) | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes
SSD MobileNet v1 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SSD MobileNet v2(TFLite) | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes
SSD MobileNet v2 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SSDLite MobileNet v2(TFLite) | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes
Tiny Yolo v2 COCO(TFLite) | [#627](https://github.com/intel/webml-polyfill/issues/627) | [#628](https://github.com/intel/webml-polyfill/issues/628) | Yes | Yes
Tiny Yolo v2 VOC(TFLite) | [#627](https://github.com/intel/webml-polyfill/issues/627) | [#628](https://github.com/intel/webml-polyfill/issues/628) | Yes | Yes

Semantic Segmentation | MPS | BNNS | WASM | WebGL
-- | -- | -- | -- | --
DeepLab  224 | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes
DeepLab  224 Atrous | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes
DeepLab  257 | [#447](https://github.com/intel/webml-polyfill/issues/447) | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes
DeepLab  257 Atrous | [#447](https://github.com/intel/webml-polyfill/issues/447) | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes
DeepLab  321 | [#447](https://github.com/intel/webml-polyfill/issues/447) | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes
DeepLab  321 Atrous | [#447](https://github.com/intel/webml-polyfill/issues/447) | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes
DeepLab  513 | [#447](https://github.com/intel/webml-polyfill/issues/447) | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes
DeepLab  513 Atrous | [#447](https://github.com/intel/webml-polyfill/issues/447) | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes

Skeleton Detection | MPS | BNNS | WASM | WebGL
-- | -- | -- | -- | --
PoseNet | Yes | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes

Facial Landmark Detection | MPS | BNNS | WASM | WebGL
-- | -- | -- | -- | --
SSD MobileNet v1  (TFLite) | [#716](https://github.com/intel/webml-polyfill/issues/716) | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes
SSD MobileNet   v2(TFLite) | [#716](https://github.com/intel/webml-polyfill/issues/716) | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes
SSDLite   MobileNet v2(TFLite) | [#716](https://github.com/intel/webml-polyfill/issues/716) | [#368](https://github.com/intel/webml-polyfill/issues/368) | Yes | Yes
Tiny Yolo   v2(TFLite) | [#627](https://github.com/intel/webml-polyfill/issues/627) | [#628](https://github.com/intel/webml-polyfill/issues/628) | Yes | Yes

Super Resolution | MPS | BNNS | WASM | WebGL
-- | -- | -- | -- | --
SRGAN 96x4 | [#637](https://github.com/intel/webml-polyfill/issues/637) | [#638](https://github.com/intel/webml-polyfill/issues/638) | [#615](https://github.com/intel/webml-polyfill/issues/615) | Yes
SRGAN 128x4 | [#637](https://github.com/intel/webml-polyfill/issues/637) | [#638](https://github.com/intel/webml-polyfill/issues/638) | [#615](https://github.com/intel/webml-polyfill/issues/615) | Yes

**Notes:**
* MPS: Chromium crashed when running the quantized models ([#717](https://github.com/intel/webml-polyfill/issues/717))
* BNNS: Chromium crashed when running the examples in hybrid mode ([#718](https://github.com/intel/webml-polyfill/issues/718))


## Linux:

Image Classification | clDNN | MKLDNN | WASM | WebGL
-- | -- | -- | -- | --
MobileNet   v1(TFLite) | Yes | Yes | Yes | Yes
MobileNet v1 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
MobileNet v2(TFLite) | Yes | Yes | Yes | Yes
MobileNet v2 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SqueezeNet(TFLite) | Yes | Yes | Yes | Yes
Inception v3(TFLite) | Yes | Yes | Yes | Yes
Inception v4(TFLite) | Yes | Yes | Yes | Yes
Inception Resnet v2(TFLite) | Yes | Yes | Yes | Yes
MobileNet v2(ONNX) | Yes | Yes | Yes | Yes
SqueezeNet(ONNX) | Yes | Yes | Yes | Yes
ResNet50 v1(ONNX) | Yes | Yes | Yes | Yes
ResNet50 v2(ONNX) | Yes | Yes | Yes | Yes
Inception v2(ONNX) | Yes | [#255](https://github.com/intel/mkl-dnn/issues/255) | Yes | Yes
DenseNet(ONNX) | [#712](https://github.com/intel/mkl-dnn/issues/712) | [#255](https://github.com/intel/mkl-dnn/issues/255) | Yes | Yes

Object Detection | clDNN | MKLDNN | WASM | WebGL
-- | -- | -- | -- | --
SSD MobileNet v1(TFLite) | Yes | Yes | Yes | Yes
SSD MobileNet v1 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SSD MobileNet v2(TFLite) | Yes | Yes | Yes | Yes
SSD MobileNet v2 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SSDLite MobileNet v2(TFLite) | Yes | Yes | Yes | Yes
Tiny Yolo v2 COCO(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#630](https://github.com/intel/webml-polyfill/issues/630) | Yes | Yes
Tiny Yolo v2 VOC(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#630](https://github.com/intel/webml-polyfill/issues/630) | Yes | Yes

Semantic Segmentation | clDNN | MKLDNN | WASM | WebGL
-- | -- | -- | -- | --
DeepLab  224 | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  224 Atrous | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  257 | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  257 Atrous | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  321 | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  321 Atrous | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  513 | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  513 Atrous | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes

Skeleton Detection | clDNN | MKLDNN | WASM | WebGL
-- | -- | -- | -- | --
PoseNet | Yes | Yes | Yes | Yes

Facial Landmark Detection | clDNN | MKLDNN | WASM | WebGL
-- | -- | -- | -- | --
SSD MobileNet   v1(TFLite) | Yes | Yes | Yes | Yes
SSD MobileNet   v2(TFLite) | Yes | Yes | Yes | Yes
SSDLite   MobileNet v2(TFLite) | Yes | Yes | Yes | Yes
Tiny Yolo   v2(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#630](https://github.com/intel/webml-polyfill/issues/630) | Yes | Yes

Super Resolution | clDNN | MKLDNN | WASM | WebGL
-- | -- | -- | -- | --
SRGAN 96x4 | [#639](https://github.com/intel/webml-polyfill/issues/639) | [#640](https://github.com/intel/webml-polyfill/issues/640) | [#615](https://github.com/intel/webml-polyfill/issues/615) | Yes
SRGAN 128x4 | [#639](https://github.com/intel/webml-polyfill/issues/639) | [#640](https://github.com/intel/webml-polyfill/issues/640) | [#615](https://github.com/intel/webml-polyfill/issues/615) | Yes

## Windows:

Image Classification | clDNN | MKLDNN | WASM | WebGL
-- | -- | -- | -- | --
MobileNet   v1(TFLite) | Yes | Yes | Yes | Yes
MobileNet v1 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
MobileNet v2(TFLite) | Yes | Yes | Yes | Yes
MobileNet v2 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SqueezeNet(TFLite) | Yes | Yes | Yes | Yes
Inception v3(TFLite) | Yes | Yes | Yes | Yes
Inception v4(TFLite) | Yes | Yes | Yes | Yes
Inception Resnet v2(TFLite) | Yes | Yes | Yes | Yes
MobileNet v2(ONNX) | Yes | Yes | Yes | Yes
SqueezeNet(ONNX) | Yes | Yes | Yes | Yes
ResNet50 v1(ONNX) | Yes | Yes | Yes | Yes
ResNet50 v2(ONNX) | Yes | Yes | Yes | Yes
Inception v2(ONNX) | Yes | [#255](https://github.com/intel/mkl-dnn/issues/255) | Yes | Yes
DenseNet(ONNX) | Yes | [#255](https://github.com/intel/mkl-dnn/issues/255) | Yes | Yes

Object Detection | clDNN | MKLDNN | WASM | WebGL
-- | -- | -- | -- | --
SSD MobileNet v1(TFLite) | Yes | Yes | Yes | Yes
SSD MobileNet v1 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SSD MobileNet v2(TFLite) | Yes | Yes | Yes | Yes
SSD MobileNet v2 Quant(TFLite) | [#74](https://github.com/intel/webml-polyfill/issues/74) | [#74](https://github.com/intel/webml-polyfill/issues/74) | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SSDLite MobileNet v2(TFLite) | Yes | Yes | Yes | Yes
Tiny Yolo v2 COCO(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#630](https://github.com/intel/webml-polyfill/issues/630) | Yes | Yes
Tiny Yolo v2 VOC(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#630](https://github.com/intel/webml-polyfill/issues/630) | Yes | Yes

Semantic Segmentation | clDNN | MKLDNN | WASM | WebGL
-- | -- | -- | -- | --
DeepLab  224 | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  224 Atrous | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  257 | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  257 Atrous | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  321 | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  321 Atrous | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  513 | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes
DeepLab  513 Atrous | Yes | [#461](https://github.com/intel/webml-polyfill/issues/461) | Yes | Yes

Skeleton Detection | clDNN | MKLDNN | WASM | WebGL
-- | -- | -- | -- | --
PoseNet | Yes | Yes | Yes | Yes

Facial Landmark Detection | clDNN | MKLDNN | WASM | WebGL
-- | -- | -- | -- | --
SSD MobileNet   v1(TFLite) | Yes | Yes | Yes | Yes
SSD MobileNet   v2(TFLite) | Yes | Yes | Yes | Yes
SSDLite   MobileNet v2(TFLite) | Yes | Yes | Yes | Yes
Tiny Yolo   v2(TFLite) | [#629](https://github.com/intel/webml-polyfill/issues/629) | [#630](https://github.com/intel/webml-polyfill/issues/630) | Yes | Yes

Super Resolution | clDNN | MKLDNN | WASM | WebGL
-- | -- | -- | -- | --
SRGAN 96x4 | [#639](https://github.com/intel/webml-polyfill/issues/639) | [#640](https://github.com/intel/webml-polyfill/issues/640) | [#615](https://github.com/intel/webml-polyfill/issues/615) | Yes
SRGAN 128x4 | [#639](https://github.com/intel/webml-polyfill/issues/639) | [#640](https://github.com/intel/webml-polyfill/issues/640) | [#615](https://github.com/intel/webml-polyfill/issues/615) | [#720](https://github.com/intel/webml-polyfill/issues/720)

## Android:

Image Classification | SUSTAINED_SPEED | WASM | WebGL
-- | -- | -- | --
MobileNet   v1(TFLite) | Yes | Yes | Yes
MobileNet v1 Quant(TFLite) | Yes | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
MobileNet v2(TFLite) | Yes | Yes | Yes
MobileNet v2 Quant(TFLite) | Yes | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SqueezeNet(TFLite) | Yes | Yes | Yes
Inception v3(TFLite) | Yes | Yes[1] | Yes
Inception v4(TFLite) | Yes | Yes[1] | Yes
Inception Resnet v2(TFLite) | Yes | Yes[1] | Yes
MobileNet v2(ONNX) | Yes | Yes | Yes
SqueezeNet(ONNX) | Yes | Yes | Yes
ResNet50 v1(ONNX) | Yes | Yes[1] | Yes
ResNet50 v2(ONNX) | Yes | Yes[1] | Yes
Inception v2(ONNX) | Yes | Yes | Yes
DenseNet(ONNX) | [#714](https://github.com/intel/webml-polyfill/issues/714) | Yes | Yes

Object Detection | SUSTAINED_SPEED | WASM | WebGL
-- | -- | -- | --
SSD MobileNet v1(TFLite) | Yes | Yes | Yes
SSD MobileNet v1 Quant(TFLite) | Yes | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SSD MobileNet v2(TFLite) | Yes | Yes | Yes
SSD MobileNet v2 Quant(TFLite) | Yes | Yes | [#74](https://github.com/intel/webml-polyfill/issues/74)
SSDLite MobileNet v2(TFLite) | Yes | Yes | Yes
Tiny Yolo v2 COCO(TFLite) | [#631](https://github.com/intel/webml-polyfill/issues/631) | Yes | Yes
Tiny Yolo v2 VOC(TFLite) | [#631](https://github.com/intel/webml-polyfill/issues/631) | Yes | Yes


Semantic Segmentation | SUSTAINED_SPEED | WASM | WebGL
-- | -- | -- | --
DeepLab  224 | Yes | Yes | Yes
DeepLab  224 Atrous | [#415](https://github.com/intel/webml-polyfill/issues/415) | Yes | Yes
DeepLab  257 | Yes | Yes | Yes
DeepLab  257 Atrous | [#415](https://github.com/intel/webml-polyfill/issues/415) | Yes | Yes
DeepLab  321 | Yes | Yes | Yes
DeepLab  321 Atrous | [#415](https://github.com/intel/webml-polyfill/issues/415) | Yes | Yes
DeepLab  513 | Yes | Yes | Yes
DeepLab  513 Atrous | [#415](https://github.com/intel/webml-polyfill/issues/415) | Yes | Yes

Skeleton Detection | SUSTAINED_SPEED | WASM | WebGL
-- | -- | -- | --
PoseNet | Yes[2] | Yes | Yes

Facial Landmark Detection | SUSTAINED_SPEED | WASM | WebGL
-- | -- | -- | --
SSD MobileNet   v1(TFLite) | Yes | Yes | Yes
SSD MobileNet   v2(TFLite) | Yes | Yes | Yes
SSDLite   MobileNet v2(TFLite) | Yes | Yes | Yes
Tiny Yolo   v2(TFLite) | [#631](https://github.com/intel/webml-polyfill/issues/631) | Yes | Yes

Super Resolution | SUSTAINED_SPEED | WASM | WebGL
-- | -- | -- | --
SRGAN 96x4 | [#641](https://github.com/intel/webml-polyfill/issues/641) | [#615](https://github.com/intel/webml-polyfill/issues/615) | Yes
SRGAN 128x4 | [#641](https://github.com/intel/webml-polyfill/issues/641) | [#615](https://github.com/intel/webml-polyfill/issues/615) | [#720](https://github.com/intel/webml-polyfill/issues/720)


**Notes:**
* [1]: The large size model may not work on Android WASM due to [#441](https://github.com/intel/webml-polyfill/issues/441), restarting the browser or rebooting the device may resolve this issue. 
* [2]: Android NNAPI only supports PoseNet without atrous.


