OpenCVビルド情報、CUDA情報取得
-----
## OpenCVビルド情報取得
<code>cv::getBuildInformation</code>メソッドを使うことでOpenCVビルド時のカスタマイズ情報を取得することができます．詳細は[公式APIドキュメントの説明](http://docs.opencv.org/3.0-rc1/db/de0/group__core__utils.html#ga0ae377100bc03ce22322926bba7fdbb5)を参照ください．

※このAPIを使うには<code>opencv2/core/utility.hpp</code>をインクルードする必要があります．

## CUDA情報取得取得
<code>cv::cuda::printShortCudaDeviceInfo</code>メソッドを使うことで動作環境におけるCUDA情報を取得することができます．より詳細な情報を取得したい場合は<code>cv::cuda::printCudaDeviceInfo</code>メソッドを使ってください．

※このAPIを使うには<code>opencv2/core/cuda.hpp</code>をインクルードする必要があります．

## サンプルコード
```C++
#include <opencv2/core.hpp>
#include <opencv2/core/utility.hpp>
#include <opencv2/core/cuda.hpp>
#include <iostream>

int main(int argc, const char* argv[])
{
    // (1) OpenCVビルド情報を表示する
    std::cout << cv::getBuildInformation() << std::endl;

    // (2) CUDA情報を表示する
    cv::cuda::printShortCudaDeviceInfo(cv::cuda::getDevice());
    return 0;
}
```

## 出力例
### cv::cuda::printShortCudaDeviceInfo出力例
```
Device 0:  "GeForce GTX 680"  2048Mb, sm_30, 1536 cores, Driver/Runtime ver.6.50/6.50
```

### cv::cuda::printCudaDeviceInfo出力例
```
*** CUDA Device Query (Runtime API) version (CUDART static linking) *** 

Device count: 1

Device 0: "GeForce GTX 680"
  CUDA Driver Version / Runtime Version          6.50 / 6.50
  CUDA Capability Major/Minor version number:    3.0
  Total amount of global memory:                 2048 MBytes (2147483648 bytes)
  ( 8) Multiprocessors x (192) CUDA Cores/MP:     1536 CUDA Cores
  GPU Clock Speed:                               1.06 GHz
  Max Texture Dimension Size (x,y,z)             1D=(65536), 2D=(65536,65536), 3D=(4096,4096,4096)
  Max Layered Texture Size (dim) x layers        1D=(16384) x 2048, 2D=(16384,16384) x 2048
  Total amount of constant memory:               65536 bytes
  Total amount of shared memory per block:       49152 bytes
  Total number of registers available per block: 65536
  Warp size:                                     32
  Maximum number of threads per block:           1024
  Maximum sizes of each dimension of a block:    1024 x 1024 x 64
  Maximum sizes of each dimension of a grid:     2147483647 x 65535 x 65535
  Maximum memory pitch:                          2147483647 bytes
  Texture alignment:                             512 bytes
  Concurrent copy and execution:                 Yes with 1 copy engine(s)
  Run time limit on kernels:                     Yes
  Integrated GPU sharing Host Memory:            No
  Support host page-locked memory mapping:       Yes
  Concurrent kernel execution:                   Yes
  Alignment requirement for Surfaces:            Yes
  Device has ECC support enabled:                No
  Device is using TCC driver mode:               No
  Device supports Unified Addressing (UVA):      Yes
  Device PCI Bus ID / PCI location ID:           2 / 0
  Compute Mode:
      Default (multiple host threads can use ::cudaSetDevice() with device simultaneously) 

deviceQuery, CUDA Driver = CUDART, CUDA Driver Version  = 6.50, CUDA Runtime Version = 6.50, NumDevs = 1
```

## 備考
筆者は[OpenCV 3.0.0-rc1](https://github.com/Itseez/opencv/releases/tag/3.0.0-rc1)で動作確認しました．