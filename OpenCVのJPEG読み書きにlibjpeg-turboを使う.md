OpenCVのJPEG読み書きにlibjpeg turboを使う
-----

## はじめに
[libjpeg turbo](http://libjpeg-turbo.virtualgl.org/)はSIMD命令を用いた実装により高速化が図られているJPEG圧縮・展開ライブラリです．OpenCVにおけるJPEG圧縮・展開は通常[libjpeg](http://www.ijg.org/)を用いますが，ここでは[libjpeg turbo](http://libjpeg-turbo.virtualgl.org/)を用いる方法を紹介します．

## 使い方
1. 2015/8/16時点で最新の[libjpeg-turbo 1.4.1](http://sourceforge.net/projects/libjpeg-turbo/files/1.4.1/)を入手します．<br>Windows 64bitの場合，インストーラは<code>libjpeg-turbo-1.4.1-vc64.exe</code>です<br>（Windows 32bitの場合は<code>libjpeg-turbo-1.4.1-vc.exe</code>）．
2. <code>libjpeg-turbo-1.4.1-vc64.exe</code>を実行してインストールします．<br>この例ではデフォルトのインストール先である<code>C:/libjpeg-turbo64</code>にインストールします．
3. OpenCVをビルドするためにcmake-guiを起動します．
4. cmake-guiで<code>WITH_JPEG</code>をONにします．
5. cmake-guiで<code>BUILD_JPEG</code>をOFFにします．
6. cmake-guiで<code>JPEG_INCLUDE_DIR</code>エントリをPATHとして追加します．<br>Valueはインストール先のインクルードディレクトリ<code>C:/libjpeg-turbo64/include</code>とします．
7. cmake-guiで<code>JPEG_LIBRARY</code>エントリをFILEPATHとして追加します．<br>Valueはインストールしたライブラリ<code>C:/libjpeg-turbo64/lib/jpeg-static.lib</code>とします．
8. cmake-guiで<code>Configure</code>ボタンを押下します．
9. cmake-guiで<code>Generate</code>ボタンを押下し，OpenCV.slnを生成します．

## 使い方（コマンドライン）
コマンドラインでCMakeを実行する場合は以下のようなオプションを付与することで同様のことが行えます．

```
-D WITH_JPEG=ON ^
-D BUILD_JPEG=OFF ^
-D JPEG_INCLUDE_DIR="C:/libjpeg-turbo64/include" ^
-D JPEG_LIBRARY="C:/libjpeg-turbo64/lib/jpeg-static.lib" ^
```

## 参照するライブラリ
<code>C:/libjpeg-turbo64/lib</code>には以下の4つのライブラリが含まれています．
- jpeg.lib（DLLインポートライブラリ/libjpeg API）
- jpeg-static.lib（スタティックライブラリ/libjpeg API）
- turbojpeg.lib（DLLインポートライブラリ/libjpeg API+TurboJPEG API）
- turbojpeg-static.lib（スタティックライブラリ/libjpeg API+TurboJPEG API）

現行のOpenCVではTurboJPEG APIを使用していないため，前述の手順では<code>jpeg-static.lib</code>を使用しています．
TurboJPEG APIについては以下のURLを参照下さい．
- <http://www.libjpeg-turbo.org/About/TurboJPEG>
- <https://cdn.rawgit.com/libjpeg-turbo/libjpeg-turbo/1.4.x/doc/html/group___turbo_j_p_e_g.html>

## 備考
筆者は[OpenCV 3.0.0](https://github.com/opencv/opencv/releases/tag/3.0.0)で動作確認しました．