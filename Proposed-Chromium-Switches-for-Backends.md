| Platform  | Chromium Command Line Switches | Fast | Sustained | Low |
| ----------| ------------------------------ | ------------- | ------------- | ------------- |
| Windows | --use-dml | DNNL| DirectML | DirectML |
| Windows | w/o --use-dml | DNNL| clDNN |  |
| Linux | --use-inference-engine | IE-MKLDNN | IE-clDNN | IE-MYRIAD |
| Linux | w/o --use-inference-engine | DNNL| clDNN |  |
| macOS | --use-dnnl| DNNL| MPS |  |
| macOS | w/o --use-dnnl| BNNS | MPS |  |