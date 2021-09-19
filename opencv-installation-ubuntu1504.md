# OpenCVビルド(Ubuntu 15.04)
- [OpenCV 3.0](#opencv3.0.0)

<a name="opencv3.0.0"></a>
## OpenCV 3.0
- [パッケージのインストール](#pkg_install_ubuntu1504)
- [OpenCVのインストール](#opencv_install_ubuntu1504)
- [動作確認](#checking_ubuntu1504)

<a name="pkg_install_ubuntu1504"></a>
### パッケージのインストール
<code>apt-get</code>コマンドを用いて各種パッケージをインストールする

#### 開発ツール
```
sudo apt-get -yV install build-essential
sudo apt-get -yV install cmake
```

#### 行列演算
```
sudo apt-get -yV install libeigen3-dev
```

#### GUIフレームワーク関連
```
sudo apt-get -yV install libgtk2.0-dev
sudo apt-get -yV install libgtkglext1-dev
sudo apt-get -yV install libqt4-dev
sudo apt-get -yV install freeglut3-dev
```

#### 並列処理関連
```
sudo apt-get -yV install opencl-headers
sudo apt-get -yV install libtbb-dev
```

#### 画像フォーマット関連
```
sudo apt-get -yV install libjpeg-dev
sudo apt-get -yV install libjasper-dev
sudo apt-get -yV install libpng++-dev
sudo apt-get -yV install libtiff-dev
sudo apt-get -yV install libopenexr-dev
sudo apt-get -yV install libwebp-dev
```

#### 動画像関連

```
sudo apt-get -yV install libavcodec-dev
sudo apt-get -yV install libavformat-dev
sudo apt-get -yV install libavutil-dev
sudo apt-get -yV install libswscale-dev
sudo apt-get -yV install libavresample-dev
```

#### Python関連
```
sudo apt-get -yV install libpython3.4-dev
sudo apt-get -yV install python-numpy python-scipy python-matplotlib
sudo apt-get -yV install python3-numpy python3-scipy python3-matplotlib
```

---

<a name="opencv_install_ubuntu1504"></a>
### OpenCVのインストール
#### ソースの入手
<https://github.com/opencv/opencv/releases/tag/3.0.0>からopencv-3.0.0.tar.gzを入手して展開する
```
tar xfvz opencv-3.0.0.tar.gz
```

#### CMakeの実行
<https://gist.github.com/atinfinity/aa0d4efb98837abd39bb>を参考にCMakeを実行してMakefileを生成する

#### ビルド
```
make -j4
```

#### インストール
```
sudo make install
```

#### ldconfigの実行
```
sudo ldconfig
```

---

<a name="checking_ubuntu1504"></a>
### 動作確認
#### サンプルプログラム
```C++
#include <opencv2/core.hpp>
#include <opencv2/imgcodecs.hpp>
#include <opencv2/highgui.hpp>
#include <iostream>

int main(int argc, const char* argv[])
{
  // 画像データをファイルから読み込む
  cv::Mat src = cv::imread("lena.jpg", cv::IMREAD_COLOR);

  // 画像の読み込みに失敗したらエラー終了する
  if(src.empty())
  {
    std::cerr << "Failed to open image file." << std::endl;
    return -1; 
  }

  cv::namedWindow("image", cv::WINDOW_AUTOSIZE);
  cv::imshow("image", src);
  cv::waitKey(0);
  cv::destroyAllWindows();

  return 0;
}
```

#### サンプルプログラムのコンパイル
> g++ test.cpp -I/usr/local/include/opencv2 -I/usr/local/include/opencv -L/usr/local/lib -lopencv_core -lopencv_imgcodecs -lopencv_highgui