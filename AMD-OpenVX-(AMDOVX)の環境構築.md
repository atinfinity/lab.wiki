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

## おわりに
本記事ではOpenVXのコア実装である**amdovx-core**をVisual Studioで使うための環境構築について紹介しました．

## 備考
筆者は以下の環境で動作確認しました．

- [amdovx-core](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-core/releases/tag/v0.9-beta1) v0.9.1
- [OpenCV 3.1.0](https://github.com/Itseez/opencv/releases/tag/3.1.0)
- Visual Studio 2013 Update5
- Windows 10 Pro(64bit)