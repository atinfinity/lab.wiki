MAGMAのインストール
-----

## はじめに
[MAGMA](http://icl.cs.utk.edu/magma/)(**M**atrix **A**lgebra on **G**PU and **M**ulticore **A**rchitectures)はNVIDIA GPUおよびマルチコアCPU向けの線形代数ライブラリである．ここではMAGMAのインストール手順についてまとめる（以降はCUDA ToolKitがインストール済であるものとして説明する）．

## MAGMAのインストール
[公式ドキュメント](http://icl.cs.utk.edu/projectsfiles/magma/doxygen/installing.html)にはMakefileを使ったインストール手順が書かれているが，CMakeLists.txtも提供されているため，ここではCMakeを使ったインストール手順を述べる．

### ソースコード入手
[ダウンロードページ](http://icl.cs.utk.edu/magma/software/view.html?id=251)からMAGMAのソースコード（magma-2.2.0.tar.gz）を入手する．

### ソースコード展開
下記コマンドでソースコードを展開する．

```
tar xfvz magma-2.2.0.tar.gz
cd magma-2.2.0
```

### CMakeLists.txt変更
必要に応じて筆者が作成した[パッチファイル](https://gist.github.com/atinfinity/dac779777ca872a9e2abdf1b1009a9a6)を適用する．
このパッチファイルを適用することで以下の変更が加えられる．必要に応じて変更のこと．

* Pascalアーキテクチャ向けのビルド設定追加
* MAGMAライブラリをshared libraryとして生成
* テストプログラムのビルドを無効化

### CMake実行
筆者が作成した[ビルドスクリプト](https://gist.github.com/atinfinity/1bb7bad3ed8d5f7940548f1f44967441)を実行する．
このビルドスクリプトは以下のビルド設定となっている．必要に応じて変更のこと．

* Releaseビルド
* Fortran無効
* ターゲットとしてPascalアーキテクチャを指定

### ビルドおよびインストール
下記コマンドでビルドおよびインストールを行う．

```
make -j4
sudo make install
sudo ldconfig
```

デフォルトだと<code>/usr/local/include</code>にヘッダファイル，<code>/usr/local/lib</code>以下にライブラリファイルがインストールされる．

## サンプルコード

```C++
// あとで書きます
```

## CMakeLists.txtサンプル
MAGMAを使ったプログラムのCMakeLists.txtの雛形は以下の通り．

```cmake
cmake_minimum_required(VERSION 2.8)
project(magma_simple)

find_package(CUDA REQUIRED)
find_library(MAGMA_LIBRARY magma)
set(MAGMA_INCLUDE_DIR /usr/local/include)
file(GLOB SOURCES "*.cpp" "*.c" "*.h" "*.hpp")

if(CUDA_FOUND)
  add_executable(magma_simple ${SOURCES})
  include_directories(${MAGMA_INCLUDE_DIR} ${CUDA_INCLUDE_DIRS})
  target_link_libraries(magma_simple ${MAGMA_LIBRARY} ${CUDA_LIBRARIES} ${CUDA_cublas_LIBRARY})
endif(CUDA_FOUND)

```

## 備考
筆者は以下の環境で動作確認した．

- Ubuntu 16.04 64bit
- gcc 5.4.0
- CUDA 8.0
- [MAGMA 2.2.0](http://icl.cs.utk.edu/magma/software/view.html?id=251)
- NVIDIA GTX 1060