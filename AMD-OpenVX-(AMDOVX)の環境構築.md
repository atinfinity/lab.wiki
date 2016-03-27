AMD OpenVX (AMDOVX)の環境構築
-----

## はじめに
AMDはOpenVX Implementationとして[AMD OpenVX (AMDOVX)](http://gpuopen.com/compute-product/amd-openvx/)をリリースしています（2016/3/27時点で最新バージョンは0.9.1です）．

また、AMDは以下のリポジトリで公開しています．

- [amdovx-core](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-core)
- [amdovx-modules](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-modules)

ここではOpenVXのコア実装である**amdovx-core**をVisual Studioで使うための環境構築について紹介します．

## 環境構築
### ソースの入手
<https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-core/releases>から**amdovx-core**のソースを取得します．ここでは2016/3/27時点で最新の0.9.1を用いることとします．

### 前準備
詳細は公式の[README.md](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-core/blob/master/README.md)の「Pre-requisites」に記載がありますが、私の環境で動作させるために必須だったものについて抜粋します．

> - CMake 2.8 or newer download.
> - OpenCV 3.0 download.
> - OpenCV_DIR environment variable should point to OpenCV/build folder

<code>OpenCV_DIR</code>については後述します．<br>
また，OpenCVは2016/3/27時点で最新の3.1を用いました．

### amdovx-coreのビルド
- Visual Studioコマンドプロンプトを開く
- Visual Studioコマンドプロンプトでamdovx-coreのディレクトリ（ここでは<code>amdovx-core-0.9-beta1</code>）に移動する
- amdovx-coreのディレクトリに以下のバッチファイルを作成して実行する（<code>VC_VERSION_NUM</code>や<code>OpenCV_DIR</code>は適宜ご自身の環境に合わせて書き換えてください）<br>
```
:: setting of the environment variables
set SOURCE_DIR=%~dp0
set BUILD_DIR=%SOURCE_DIR%\build
set INSTALL_DIR=%BUILD_DIR%\install
set VC_VERSION_NUM=12
set VCVARSALL_BAT="C:\Program Files (x86)\Microsoft Visual Studio %VC_VERSION_NUM%.0\VC\vcvarsall.bat"
set ARCH=amd64
set GENERATOR_NAME=Visual Studio %VC_VERSION_NUM% Win64

call %VCVARSALL_BAT% %ARCH%

mkdir build
cd build

:: runnig CMake
cmake.exe ^
-G "%GENERATOR_NAME%" ^
--build "%BUILD_DIR%" ^
-D CMAKE_CONFIGURATION_TYPES="Debug;Release" ^
-D CMAKE_INSTALL_PREFIX="%INSTALL_DIR%" ^
-D CMAKE_DISABLE_FIND_PACKAGE_OpenCL=TRUE ^
-D OpenCV_DIR="C:/dev/opencv-3.1.0/build/install" ^
%SOURCE_DIR%

:: Building the OpenVX using Visual Studio
devenv /build "Release|x64" /project "openvx" amdovx.sln
<code>
```

ビルドが成功すると<code>amdovx-core-0.9-beta1\build\openvx\Release</code>ディレクトリ下に以下のライブラリが生成されます．

- openvx.lib
- openvx.dll

## おわりに
本記事ではOpenVXのコア実装である**amdovx-core**をVisual Studioで使うための環境構築について紹介しました．

## 備考
筆者は以下の環境で動作確認しました．

- [amdovx-core](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-core/releases/tag/v0.9-beta1) v0.9.1
- [OpenCV 3.1.0](https://github.com/Itseez/opencv/releases/tag/3.1.0)
- Visual Studio 2013 Update5
- Windows 10 Pro(64bit)