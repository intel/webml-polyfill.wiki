# Running MKL-DNN on macOS 

When running MKL-DNN on macOS using --use-mkldnn, adding environment variable `LD_LIBRARY_PATH` to tell the path of libiomp.dylib is needed.

The libiomp.dylib is located at `Chromium.app/Content/Version/****/Chromium Framework.framework/Libraries`.