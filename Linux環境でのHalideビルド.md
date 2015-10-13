Linux環境でのHalideビルド
-----

## Clang、LLVMのインストール
HalideをビルドするにはClang、LLVMが必要であるため<code>apt-get</code>を使ってインストールする．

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
<https://github.com/halide/Halide/releases/tag/release_2015_09_11>からHalideのソース（Halide-release_2015_09_11.tar.gz）を入手する．

```
tar xfvz Halide-release_2015_09_11.tar.gz
cd Halide-release_2015_09_11
mkdir build
cd build
make -f ../Makefile
```