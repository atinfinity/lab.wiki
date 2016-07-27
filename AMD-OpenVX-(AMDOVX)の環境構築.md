AMD OpenVX (AMDOVX)の環境構築
-----

## はじめに
AMDはOpenVX Implementationとして[AMD OpenVX (AMDOVX)](http://gpuopen.com/compute-product/amd-openvx/)をリリースしています．<br>（2016/3/27時点で最新バージョンは0.9.1です）

また，AMDは以下のリポジトリで公開しています．

- [amdovx-core](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-core)
- [amdovx-modules](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-modules)

ここではOpenVXのコア実装である**amdovx-core**をVisual Studioで使うための環境構築について紹介します．

## 環境構築
### ソースの入手
[GitHub](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-core/releases)から**amdovx-core**のソースを取得します．<br>ここでは2016/3/27時点で最新の[0.9.1](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-core/releases/tag/v0.9-beta1)を用いることとします．<br>
また，以降の説明では<code>amdovx-core-0.9-beta1.zip</code>を展開し，<code>C:\dev</code>以下に配置したものとします．

### 前準備
詳細は公式の[README.md](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-core/blob/master/README.md)の[Pre-requisites](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-core/blob/master/README.md#pre-requisites)に記載がありますが，筆者の環境で動作させるために必須だったものについて抜粋します．

> - CMake 2.8 or newer download.
> - OpenCV 3.0 download.
> - OpenCV_DIR environment variable should point to OpenCV/build folder

具体的にはCMakeとOpenCVを事前にインストールしておきます．<br>
環境変数<code>OpenCV_DIR</code>については後述します．<br>
また，OpenCVは2016/3/27時点で最新の3.1を用いました．

### amdovx-coreのビルド
1. Visual Studioコマンドプロンプトを開く
2. Visual Studioコマンドプロンプトで**amdovx-core**のディレクトリ（ここでは<code>C:\dev\amdovx-core-0.9-beta1</code>）に移動する
3. **amdovx-core**のディレクトリに以下のバッチファイルを作成して実行する（<code>VC_VERSION_NUM</code>や<code>OpenCV_DIR</code>は適宜ご自身の環境に合わせて書き換えてください）<br>
```
:: 環境変数の設定
set SOURCE_DIR=%~dp0
set BUILD_DIR=%SOURCE_DIR%\build
set VC_VERSION_NUM=12
set VCVARSALL_BAT="C:\Program Files (x86)\Microsoft Visual Studio %VC_VERSION_NUM%.0\VC\vcvarsall.bat"
set ARCH=amd64
set GENERATOR_NAME=Visual Studio %VC_VERSION_NUM% Win64

call %VCVARSALL_BAT% %ARCH%

mkdir build
cd build

:: CMakeの実行
cmake.exe ^
-G "%GENERATOR_NAME%" ^
--build "%BUILD_DIR%" ^
-D CMAKE_CONFIGURATION_TYPES="Debug;Release" ^
-D CMAKE_DISABLE_FIND_PACKAGE_OpenCL=TRUE ^
-D OpenCV_DIR="C:/dev/opencv-3.1.0/build/install" ^
%SOURCE_DIR%

:: amdovx-coreのビルド
devenv /build "Release|x64" /project "openvx" amdovx.sln
```

環境変数<code>OpenCV_DIR</code>にはOpenCVのインストールディレクトリを指定します．<br><br>
また，**amdovx-core**はOpenCL 2.0の機能を用いた実装を有効にすることも出来るのですが，<br>筆者の環境ではOpenCL 2.0の機能を使うことができないため，CMakeオプションにて<br><code>-D CMAKE_DISABLE_FIND_PACKAGE_OpenCL=TRUE</code>を付与することでOpenCL利用を無効化しています<br>（公式のREADME.mdにもその旨が[記載されています](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-core/blob/master/README.md#build-using-cmake)）．

ビルドが成功すると<code>C:\dev\amdovx-core-0.9-beta1\build\openvx\Release</code>ディレクトリ下に以下のライブラリが生成されます．

- openvx.lib
- openvx.dll

### 環境変数の設定
環境変数<code>PATH</code>にopenvx.dllがあるディレクトリ（この例では<code>C:\dev\amdovx-core-0.9-beta1\build\openvx\Release</code>）を追加しておきます．

### プロジェクト設定
Visual Studioでプロジェクトを作成し，以下のパス，ライブラリを設定します．<br><br>
インクルードパス：<code>C:\dev\amdovx-core-0.9-beta1\openvx\include</code><br>
ライブラリパス：<code>C:\dev\amdovx-core-0.9-beta1\build\openvx\Release</code><br>
ライブラリ：<code>openvx.lib</code><br>

### 動作確認
筆者は[以前作成したサンプルプログラム](https://github.com/atinfinity/lab/wiki/%5BOpenVX-Tutorial%5DOpenVX%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E7%B0%A1%E5%8D%98%E3%81%AA%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%EF%BC%88Sobel%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%EF%BC%89)を**amdovx-core**を使い動作することを確認しました．<br>
また，前述のサンプルプログラムでは画像ファイルの入出力にOpenCVを用いているため，<br>プロジェクトに対してOpenCVのパス，ライブラリも設定しています．

## おわりに
本記事ではOpenVXのコア実装である**amdovx-core**をVisual Studioで使うための環境構築について紹介しました．

## 備考
筆者は以下の環境で動作確認しました．

- [amdovx-core](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-core/releases/tag/v0.9-beta1) v0.9.1
- [OpenCV 3.1.0](https://github.com/opencv/opencv/releases/tag/3.1.0)
- Visual Studio Professional 2013 Update5
- Windows 10 Pro(64bit)