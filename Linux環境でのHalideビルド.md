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
### ライブラリのパスを通す
<code>/etc/ld.so.conf.d/</code>にHalideのライブラリパスを記述した<code>halide.conf</code>を作成する．<br>
※ライブラリパスは各々の環境に応じて設定のこと．

**/etc/ld.so.conf.d/halide.conf**

```
/home/hoge/dev/Halide-release_2015_09_11/build/bin
```

その後，以下のコマンドを実行してライブラリパスを反映させる．

```
sudo ldconfig
```

### サンプルコードのビルド
公式サンプルコードである[lesson_01_basics.cpp](https://github.com/halide/Halide/blob/master/tutorial/lesson_01_basics.cpp)を実行する．<br>ライブラリパス，インクルードパスは各々の環境に応じて設定のこと．

```
g++ lesson_01_basics.cpp -g -I ../Halide-release_2015_09_11/build/include -L ../Halide-release_2015_09_11/build/bin -lHalide -lpthread -ldl -o lesson_01_basics -std=c++11
```

### サンプルプログラムの実行
以下のコマンドでサンプルプログラム（lesson_01_basics）を実行する．

```
./lesson_01_basics
```