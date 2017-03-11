highgui(WITH_GTK=ON)の振る舞いが違う理由を調べる
-----

## はじめに
Ubuntu 16.04でOpenCV 3.2を動かしているときにhighguiのバックエンドとしてGTK2、GTK3を使うケースでウィンドウ表示の振る舞いが違っていることに気付いたので原因を調べたときのメモ．

## サンプルコード

```C++
#include <opencv2/core.hpp>
#include <opencv2/imgcodecs.hpp>
#include <opencv2/highgui.hpp>
#include <iostream>

int main(int argc, const char* argv[])
{
  cv::Mat src = cv::imread("lena.jpg", cv::IMREAD_COLOR);
  if(src.empty())
  {
    std::cerr << "Failed to open image file." << std::endl;
    return -1; 
  }

  cv::namedWindow("image", cv::WINDOW_NORMAL);
  cv::imshow("image", src);
  cv::waitKey(0);
  cv::destroyAllWindows();

  return 0;
}
```

## 実行結果

## おわりに