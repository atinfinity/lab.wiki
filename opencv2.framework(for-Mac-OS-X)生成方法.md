opencv2.framework(for Mac OS X)生成方法
-----
## framework生成方法
1. [github](https://github.com/Itseez/opencv)から[OpenCV 3.1](https://github.com/Itseez/opencv/releases/tag/3.1.0)のソースを入手する．
1. OpenCVのソースを展開する．
1. ターミナルで以下のコマンドを実行する．※ビルドが完了するとosxディレクトリにopencv2.frameworkが生成される．<br>
<code>cd ~/\<my_working_directory></code>  
<code>python opencv-3.1.0/platforms/osx/build_framework.py osx</code>  


## 使い方
1. Xcodeのプロジェクト作成画面で「Command Line Tool」を選択する<br>
![img](http://atinfinity.info/img/opencv/osx_framework/fig01.png "img")<br><br>
1. 「C++」を選択する<br>
![img](http://atinfinity.info/img/opencv/osx_framework/fig02.png "img")<br><br>
1. 生成した「opencv2.framework」を選択してドラッグアンドドロップする<br>
![img](http://atinfinity.info/img/opencv/osx_framework/fig03.png "img")<br><br>
1. 「Copy items if needed」にチェックを入れる<br>
![img](http://atinfinity.info/img/opencv/osx_framework/fig04.png "img")<br><br>
1. Build Phasesを選択し，「+」を押下する<br>
![img](http://atinfinity.info/img/opencv/osx_framework/fig05.png "img")<br><br>
1. OpenCL.frameworkを選択する<br>
![img](http://atinfinity.info/img/opencv/osx_framework/fig06.png "img")<br><br>
1. （highguiモジュールを使う場合は）Cocoa.frameworkを選択する<br>
![img](http://atinfinity.info/img/opencv/osx_framework/fig07.png "img")

## 補足
- CMake（2.8.8以降）をインストールする必要があります．
- OpenCV 3.0以降からopencv2.framework(for Mac OS X)を生成することができます．  
- build_framework.pyを編集する（OpenCVのCMakeオプションを変更する）ことでOpenCVで有効にする機能をカスタマイズできます．

## 補足（その2）
[sazameki](https://twitter.com/sazameki)さんから以下のコメントを頂きました．<br>


<blockquote class="twitter-tweet" data-conversation="none" data-lang="ja"><p lang="ja" dir="ltr"><a href="https://twitter.com/dandelion1124">@dandelion1124</a> あ、でも「Embedded Binaries」には自動的には入らないので、バンドルにフレームワークを同梱することが前提の場合には、やはりEmbedded Binariesへのドラッグ＆ドロップが必要そうです。</p>&mdash; 風のさざめき (@sazameki) <a href="https://twitter.com/sazameki/status/715191024604164096">2016年3月30日</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

バンドルにフレームワークを同梱する場合はEmbedded Binariesへ追加する必要があるようです．<br>Embedded Binariesへの追加についてはsazamekiさんの記事，[OpenCV 3.1をOS Xで使う](https://note.mu/sazameki/n/n3cfde60ad8db)を参照ください．

## 補足（その3）
「MacPorts等で既にlibwebpをインストールしている」，かつ「framework生成で<code>WITH_WEBP</code>がON」になっている場合，imgcodecsモジュールを使う際にlibwebpもリンクするように設定する必要があります．

framework生成で<code>WITH_WEBP</code>がONになっているかはプログラム中で<code>cv::getBuildInformation()</code>を呼び，そのメッセージを確認することでわかります．以下に筆者の環境でのメッセージを抜粋します．このメッセージには「/opt/local/lib/libwebp.dylib」と表示されていることから<code>WITH_WEBP</code>がONとなっており，MacPortsでインストールしたlibwebpが参照されていることがわかります．

<pre>
  Media I/O: 
    ZLib:                        build (ver 1.2.8)
    JPEG:                        build (ver 90)
    WEBP:                        /opt/local/lib/libwebp.dylib (ver encoder: 0x0209)
</pre>

## 備考
筆者は以下の環境で動作確認しました．

- [OpenCV 3.1.0](https://github.com/Itseez/opencv/releases/tag/3.1.0)
- Xcode 7.3
- Mac OS X El Capitan(10.11.4)