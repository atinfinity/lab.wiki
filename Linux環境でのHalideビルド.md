Linux環境でのHalideビルド
-----

## はじめに
ここではUbuntu 15.04で[Halide](http://halide-lang.org/)をビルドしてサンプルコードを実行するまでの手順をまとめる．

## Clang，LLVMのインストール
HalideをビルドするにはClang，LLVMが必要であるため<code>apt-get</code>を使ってインストールする．

```
sudo apt-get install clang-3.6
sudo apt-get install clang
sudo apt-get install llvm
```

## 依存ライブラリのインストール
依存ライブラリ（libedit）を<code>apt-get</code>を使ってインストールする．

```
sudo apt-get install libedit-dev
```

## Halideのビルド
<https://github.com/halide/Halide/releases/tag/release_2015_09_11>からHalideのソース（Halide-release_2015_09_11.tar.gz）を入手する．<br>
その後，以下のコマンドでHalideをビルドする．

```
tar xfvz Halide-release_2015_09_11.tar.gz
cd Halide-release_2015_09_11
mkdir build
cd build
make -f ../Makefile
```

## 動作確認
### パスを通す
動作確認のために下記コマンドを実行してライブラリへのパスを通す．
```
export LD_LIBRARY_PATH=/home/hoge/dev/Halide-release_2015_09_11/build/bin:$LD_LIBRARY_PATH
```
### サンプルコードのビルド
公式サンプルコードである[lesson_01_basics.cpp](https://raw.githubusercontent.com/halide/Halide/master/tutorial/lesson_01_basics.cpp)を実行する．<br>ライブラリパス，インクルードパスは各々の環境に応じて設定のこと．

```
g++ lesson_01_basics.cpp -g -I ../Halide-release_2015_09_11/build/include -L ../Halide-release_2015_09_11/build/bin -lHalide -lpthread -ldl -o lesson_01 -std=c++11
```