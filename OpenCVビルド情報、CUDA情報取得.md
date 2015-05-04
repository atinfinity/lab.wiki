OpenCVビルド情報、CUDA情報取得
-----

```C++
#include <opencv2/core.hpp>
#include <opencv2/core/cuda.hpp>
#include <opencv2/core/utility.hpp>
#include <iostream>

int main(int argc, const char* argv[])
{
    //(1) Build Information
    std::cout << cv::getBuildInformation() << std::endl;

    //(2) CUDA Information
    cv::cuda::printShortCudaDeviceInfo(cv::cuda::getDevice());
    return 0;
}
```