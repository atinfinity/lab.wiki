Linux環境でのOpenCVビルド
-----

- [Ubuntu 15.04](#ubuntu15.04)

---

<a name="ubuntu15.04"></a>
## Ubuntu 15.04
### パッケージのインストール
<code>apt-get</code>コマンドを用いて各種パッケージをインストールする

#### 開発ツール
```
sudo apt-get -yV install cmake
```

#### GUIフレームワーク関連
```
sudo apt-get -yV install libgtk2.0-dev
sudo apt-get -yV install libqt4-dev
sudo apt-get -yV install freeglut3-dev
```

#### 並列処理関連
```
sudo apt-get -yV install opencl-headers
sudo apt-get -yV install libtbb-dev
sudo apt-get -yV install libeigen3-dev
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

### ソースの入手
<https://github.com/Itseez/opencv/releases/tag/3.0.0>からopencv-3.0.0.tar.gzを入手して展開する

### CMakeの実行

### ビルド
```
make -j8
```

### インストール
```
sudo make install
```

### ldconfigの実行
```
sudo ldconfig
```