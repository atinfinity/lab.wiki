AMD OpenVX (AMDOVX)の環境構築
-----

## はじめに
AMDはOpenVX Implementationとして[AMD OpenVX (AMDOVX)](http://gpuopen.com/compute-product/amd-openvx/)をリリースしています（2016/3/27時点で最新バージョンは0.9.1です）．

- https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-core
- https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-modules

ここではVisual Studioで**amdovx-core**を使うための環境構築について紹介します．

## ソースの入手
<https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-core/releases>から**amdovx-core**のソースを取得します．ここでは2016/3/27時点で最新の0.9.1を用いることとします．

## おわりに

## 備考
筆者は以下の環境で動作確認しました．

- [amdovx-core](https://github.com/GPUOpen-ProfessionalCompute-Libraries/amdovx-core/releases/tag/v0.9-beta1) v0.9.1
- [OpenCV 3.1.0](https://github.com/Itseez/opencv/releases/tag/3.1.0)
- Visual Studio 2013 Update5
- Windows 10 Pro(64bit)