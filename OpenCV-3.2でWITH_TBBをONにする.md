OpenCV 3.2でWITH_TBBをONにする
-----

## はじめに
Window環境において，OpenCV 3.1まではCMakeでビルドする際に

* 環境変数<code>TBB_INCLUDE_DIR</code>にTBBのインクルードパスを設定する
* <code>WITH_TBB</code>をONにする

ことでTBBを検出して，TBB実装が有効になっていました・・・が[Updated TBB search #7757](https://github.com/opencv/opencv/pull/7757)の変更の影響でこの方法ではTBBが検出できなくなってしまいました．

ここではWindow環境かつOpenCV 3.2で<code>WITH_TBB</code>をONにする方法を紹介します．

## 手順
### TBBの入手
[リリースページ](https://github.com/01org/tbb/releases)からWindows向けのライブラリを入手します．以降はtbb2017_20170226oss_win.zipをダウンロードしたものとして説明を行います．

### ライブラリの配置
zipファイルを展開して適当な場所に置きます．以降は<code>C:\dev</code>以下に置いたものとして説明を行います．

## おわりに
ここではWindow環境かつOpenCV 3.2で<code>WITH_TBB</code>をONにする方法を紹介しました．