OpenCVメモリ使用量計測
-----

```C++
#include <opencv2/core/core.hpp>
#include <opencv2/imgcodecs.hpp>
#include <opencv2/imgproc/imgproc.hpp>
#include <iostream>

#define ENABLE_MEASURE_MEMORY

#ifndef ENABLE_MEASURE_MEMORY
#define MEASURE_MEMORY(x) {x;}
#else
#define MEASURE_MEMORY(x) { \
    size_t memOnStart = cv::memorySnapshot().allocatedMemory; x;\
    size_t memOnEnd   = cv::memorySnapshot().allocatedMemory;   \
    std::cout << #x << "," << "\t" << memOnStart / (1024.0*1024.0) << "[MB]" \
    << " -> " << \
    memOnEnd / (1024.0*1024.0) << "[MB]" << std::endl; }
#endif

int main(int argc, char** argv)
{
    cv::Mat src, dst;
    MEASURE_MEMORY(src = cv::imread("lena.jpg", cv::IMREAD_COLOR));
    MEASURE_MEMORY(cv::resize(src, dst, cv::Size(), 5.0, 5.0));
    MEASURE_MEMORY(dst.release());
    return 0;
}
```