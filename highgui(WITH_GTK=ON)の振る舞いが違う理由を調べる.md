highgui(WITH_GTK=ON)の振る舞いが違う理由を調べる
-----

## はじめに
Ubuntu 16.04でOpenCV 3.2を動かしているときにhighguiのバックエンドとしてGTK2，GTK3を使うケースでウィンドウ表示の振る舞いが違っていることに気付いたので原因を調べたときのメモ書きです．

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
前述のサンプルコードを実行した結果を以下に示します．<br>
この結果よりhighguiのバックエンドとしてGTK2，GTK3を使った場合でウィンドウ表示の振る舞いが違っていることがわかります．

- GTK2版
  - 320x240のウィンドウに合わせたウィンドウ表示
  - ウィンドウはユーザがリサイズ可
- GTK3版
  - 画像サイズに合わせたウィンドウ表示
  - ウィンドウはユーザがリサイズ可

| ![GTK2](http://atinfinity.info/img/opencv/highgui_gtk/highgui_gtk2.png "GTK2")| ![GTK3](http://atinfinity.info/img/opencv/highgui_gtk/highgui_gtk3.png "GTK3")|
|:--:|:--:|
| GTK2 | GTK3 |

## 調査
なぜこのような差異が出るのかわからなかったので[modules/highgui/src/window_gtk.cpp](https://github.com/opencv/opencv/blob/3.2.0/modules/highgui/src/window_gtk.cpp#L462-L469)の処理を読んだところ，GTK2とGTK3を使う場合でフラグを使ったウィンドウサイズのハンドリングが異なることがわかりました．

詳細は下記関数の実装を参照ください．

- GTK2版: [cvImageWidget_size_request](https://github.com/opencv/opencv/blob/3.2.0/modules/highgui/src/window_gtk.cpp#L301)関数
- GTK3版: [cvImageWidget_get_preferred_width](https://github.com/opencv/opencv/blob/3.2.0/modules/highgui/src/window_gtk.cpp#L252)関数，[cvImageWidget_get_preferred_height](https://github.com/opencv/opencv/blob/3.2.0/modules/highgui/src/window_gtk.cpp#L276)関数 

## OpenCVのバグなのか？
[公式ドキュメント](http://docs.opencv.org/3.2.0/d7/dfc/group__highgui.html#gabf7d2c5625bc59ac130287f925557ac3)を読むと<code>WINDOW_NORMAL</code>フラグは**「ユーザがリサイズ可能なウィンドウにする」**ということを規定しています．GTK2，GTK3どちらを使ったケースもウィンドウ表示の振る舞いは違うものの**「ユーザがリサイズ可能なウィンドウ」**となっているため，OpenCVの仕様には反していないように思えます．

とはいえ，フラグを使ったウィンドウサイズのハンドリングをGTK2，GTK3で変える必要性も見当たらないので，個人的には振る舞いを統一してほしい気もします．

## 備考
筆者は以下の環境で動作確認しました．
- [OpenCV 3.2.0](https://github.com/opencv/opencv/releases/tag/3.2.0)
- Ubuntu 16.04 64bit
- gcc 5.4.0