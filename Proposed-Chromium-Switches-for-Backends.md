| Platform  | Chromium Command Line Switches | Fast | Sustained | Low |
| ----------| ------------------------------ | ------------- | ------------- | ------------- |
| Windows | --use-dml | MKLDNN | DirectML | DirectML |
| Windows | w/o --use-dml | MKLDNN | clDNN |  |
| Linux | --use-inference-engine | IE-MKLDNN | IE-clDNN | IE-MYRIAD |
| Linux | w/o --use-inference-engine | MKLDNN | clDNN |  |
| macOS | --use-mkldnn-mac | MKLDNN | MPS |  |
| macOS | w/o --use-mkldnn-mac | BNNS | MPS |  |