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
前述のサンプルコードを実行した結果を以下に示します．
この結果よりhighguiのバックエンドとしてGTK2、GTK3を使った場合でウィンドウ表示の振る舞いが違っていることがわかります．

| ![GTK2](http://atinfinity.info/img/opencv/highgui_gtk/highgui_gtk2.png "GTK2")| ![GTK3](http://atinfinity.info/img/opencv/highgui_gtk/highgui_gtk3.png "GTK3")|
|:--:|:--:|
| GTK2 | GTK3 |


## おわりに

## 備考
筆者は以下の環境で動作確認しました．
- [OpenCV 3.2.0](https://github.com/opencv/opencv/releases/tag/3.2.0)
- Ubuntu 16.04 64bit
- gcc 5.4.0