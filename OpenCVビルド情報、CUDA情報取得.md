OpenCVビルド情報、CUDA情報取得
-----
## OpenCVビルド情報取得
<code>cv::getBuildInformation</code>メソッドを使うことでOpenCVビルド時のカスタマイズ情報を取得することができます．詳細は[公式APIドキュメントの説明](http://docs.opencv.org/2.4.11/modules/core/doc/utility_and_system_functions_and_macros.html#getbuildinformation)を参照ください．

※このAPIを使うには<code>opencv2/core/utility.hpp</code>をインクルードする必要があります．

## CUDA情報取得取得
<code>cv::cuda::printShortCudaDeviceInfo</code>メソッドを使うことで動作環境におけるCUDA情報を取得することができます．より詳細な情報を取得したい場合は<code>cv::cuda::printCudaDeviceInfo</code>メソッドを使ってください．

※このAPIを使うには<code>opencv2/core/cuda.hpp</code>をインクルードする必要があります．

## サンプルコード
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

## 備考
筆者は[OpenCV 2.4.11](https://github.com/Itseez/opencv/releases/tag/2.4.11)で動作確認しました．