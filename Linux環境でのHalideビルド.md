Linux環境でのHalideビルド
-----

## Clang、LLVMのインストール
```
sudo apt-get install clang-3.6
sudo apt-get install clang
sudo apt-get install llvm
```

## 依存ライブラリのインストール
```
sudo apt-get install libedit-dev
```

## Halideのビルド
```
tar xfvz Halide-release_2015_09_11.tar.gz
cd Halide-release_2015_09_11
mkdir build
cd build
make -f ../Makefile
```