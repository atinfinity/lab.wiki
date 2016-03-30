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

## 備考
筆者は以下の環境で動作確認しました．

- [OpenCV 3.1.0](https://github.com/Itseez/opencv/releases/tag/3.1.0)
- Xcode 7
- Mac OS X El Capitan