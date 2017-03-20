MAGMAのインストール
-----

## はじめに
[MAGMA](http://icl.cs.utk.edu/magma/)(**M**atrix **A**lgebra on **G**PU and **M**ulticore **A**rchitectures)とはNVIDIA GPU向けの線形代数ライブラリです．

## MAGMAのインストール
### ソースコード入手
[ダウンロードページ](http://icl.cs.utk.edu/magma/software/view.html?id=251)からソースコード（magma-2.2.0.tar.gz）を入手する

### ソースコード展開
```
tar xfvz magma-2.2.0.tar.gz
cd magma-2.2.0
```

### CMake実行
[ここ](https://gist.github.com/atinfinity/1bb7bad3ed8d5f7940548f1f44967441)にあるビルドスクリプトを実行する．
以下の設定となっているため，必要に応じて変更のこと．

* Releaseビルド
* Fortran無効
* ターゲットとしてPascalアーキテクチャを指定