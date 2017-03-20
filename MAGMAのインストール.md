MAGMAのインストール
-----

## はじめに
[MAGMA](http://icl.cs.utk.edu/magma/)(**M**atrix **A**lgebra on **G**PU and **M**ulticore **A**rchitectures)はNVIDIA GPU向けの線形代数ライブラリである．ここではMAGMAのインストール手順について説明する．

# 開発環境

## MAGMAのインストール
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
このパッチファイルを適用することで以下のような変更が加えられる．

* Pascalアーキテクチャ向けのビルド設定追加
* MAGMAライブラリをshared libraryとして生成
* テストプログラムのビルドを無効化

### CMake実行
[公式ドキュメント](http://icl.cs.utk.edu/projectsfiles/magma/doxygen/installing.html)にはMakefileを使ったインストール手順が書かれているが，ソースコード内にCMakeLists.txtも提供されているため，ここではCMakeを使ったインストール手順を述べる．

筆者が作成した[ビルドスクリプト](https://gist.github.com/atinfinity/1bb7bad3ed8d5f7940548f1f44967441)を実行する．
以下の設定となっているため，必要に応じて変更のこと．

* Releaseビルド
* Fortran無効
* ターゲットとしてPascalアーキテクチャを指定

### ビルド、インストール
```
make -j4
sudo make install
sudo ldconfig
```

デフォルトだと<code>/usr/local/include</code>にヘッダファイル，<code>/usr/local/lib</code>以下にライブラリファイルがインストールされる．