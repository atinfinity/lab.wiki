Linux環境でのHalideビルド
-----

- [Halide-release_2015_09_11(Ubuntu 15.04)](#ubuntu15.04)
- [Halide-release_2016_10_25(Ubuntu 16.04)](#ubuntu16.04)

---

<a name="ubuntu15.04"></a>
## Halide-release_2015_09_11(Ubuntu 15.04)
### はじめに
ここではUbuntu 15.04で[Halide](http://halide-lang.org/)をビルドしてサンプルコードを実行するまでの手順をまとめる．

### Clang，LLVMのインストール
HalideをビルドするにはClang，LLVMが必要であるため<code>apt-get</code>を使ってインストールする．

```
sudo apt-get install clang
sudo apt-get install llvm
```

### 依存ライブラリのインストール
依存ライブラリ（libedit）を<code>apt-get</code>を使ってインストールする．

```
sudo apt-get install libedit-dev
```

### Halideのビルド
<https://github.com/halide/Halide/releases/tag/release_2015_09_11>からHalideのソース（Halide-release_2015_09_11.tar.gz）を入手する．<br>
その後，以下のコマンドでHalideをビルドする．

```
tar xfvz Halide-release_2015_09_11.tar.gz
cd Halide-release_2015_09_11
mkdir build
cd build
make -f ../Makefile
```

### 動作確認
#### ライブラリのパスを通す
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

#### サンプルコードのビルド
公式サンプルコードである[lesson_01_basics.cpp](https://github.com/halide/Halide/blob/release_2015_09_11/tutorial/lesson_01_basics.cpp)を実行する．<br>ライブラリパス，インクルードパスは各々の環境に応じて設定のこと．

```
g++ lesson_01_basics.cpp -g -I ../Halide-release_2015_09_11/build/include -L ../Halide-release_2015_09_11/build/bin -lHalide -lpthread -ldl -o lesson_01_basics -std=c++11
```

また，CMakeを使ってビルドする場合は[Halideを使ったプログラムのCMakeサンプル](https://github.com/atinfinity/lab/wiki/Halide%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E3%81%AECMake%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB)を参考ください．

#### サンプルプログラムの実行
以下のコマンドでサンプルプログラム（lesson_01_basics）を実行する．

```
./lesson_01_basics
```

実行後，<code>Success!</code>という文字列が表示されていれば正常に実行できている．

<a name="ubuntu16.04"></a>
## Halide-release_2016_10_25(Ubuntu 16.04)
### はじめに
ここではUbuntu 16.04で[Halide](http://halide-lang.org/)をビルドしてサンプルコードを実行するまでの手順をまとめる．

### Clang，LLVMのインストール
HalideをビルドするにはClang，LLVMが必要であるため，ソースからビルドしてインストールする．
そのため，まず公式svnよりLLVM 3.9のソースコードを取得する．

```
svn co https://llvm.org/svn/llvm-project/llvm/branches/release_39 llvm3.9
svn co https://llvm.org/svn/llvm-project/cfe/branches/release_39 llvm3.9/tools/clang
```

その後，CMakeを使ってビルドする．ただし，[公式のREADME.md](https://github.com/halide/Halide/blob/release_2016_10_25/README.md)では<code>-DLLVM_TARGETS_TO_BUILD="X86;ARM;NVPTX;AArch64;Mips;PowerPC"</code>となっているが，筆者の環境で不要なターゲットは除外している．

```
cd llvm3.9
mkdir build
cd build
cmake -DLLVM_ENABLE_TERMINFO=OFF -DLLVM_TARGETS_TO_BUILD="X86;NVPTX" -DLLVM_ENABLE_ASSERTIONS=ON -DCMAKE_BUILD_TYPE=Release ..
make -j8
```

そして，以下の記述を.bashrcに追加する（<code>&lt;path to llvm&gt;</code>にはLLVMをインストールしたパスを設定のこと）．

```
export LLVM_CONFIG=<path to llvm>/build/bin/llvm-config
export CLANG=<path to llvm>/build/bin/clang
```

### Halideのビルド
<https://github.com/halide/Halide/releases/tag/release_2016_10_25>からHalideのソース（Halide-release_2016_10_25.tar.gz）を入手する．<br>
その後，以下のコマンドでHalideをビルドする．

```
tar xfvz Halide-release_2016_10_25.tar.gz
cd Halide-release_2016_10_25
mkdir build
cd build
make -f ../Makefile
```

### 動作確認
#### サンプルコードのビルド
公式サンプルコードである[lesson_01_basics.cpp](https://github.com/halide/Halide/blob/release_2016_10_25/tutorial/lesson_01_basics.cpp)を実行する．<br>ライブラリパス，インクルードパスは各々の環境に応じて設定のこと．

```
g++ lesson_01_basics.cpp -g -I ../Halide-release_2016_10_25/build/include -L ../Halide-release_2016_10_25/build/bin -lHalide -lpthread -ldl -o lesson_01_basics -std=c++11
```

また，CMakeを使ってビルドする場合は[Halideを使ったプログラムのCMakeサンプル](https://github.com/atinfinity/lab/wiki/Halide%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E3%81%AECMake%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB)を参考のこと．

#### サンプルプログラムの実行
以下のコマンドでサンプルプログラム（lesson_01_basics）を実行する．

```
./lesson_01_basics
```

実行後，<code>Success!</code>という文字列が表示されていれば正常に実行できている．