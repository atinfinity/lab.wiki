opencv2.framework(for Mac OS X)生成方法
-----
## framework生成方法
1. [github](https://github.com/Itseez/opencv)からmasterブランチのコードを取得する．
1. ターミナルで以下のコマンドを実行する．
<code>cd ~/\<my_working_directory></code>  
<code>python opencv-master/platforms/osx/build_framework.py osx</code>  
※ビルドが完了するとosxディレクトリにopencv2.frameworkが生成される．

## 使い方
1. [こちら](http://www.atinfinity.info/wiki/index.php?OpenCV%2FOpenCV%202.4.6.1%20Framework%20for%20Mac%20OS%20X)の「opencv2.frameworkの使い方」を参考にしてプロジェクトにインポートする．

## 注意点
- Cocoa.framework/OpenCL.frameworkを追加でインポートする必要があります．
- CMake（2.8.8以降）をインストールする必要があります．
- masterブランチでのみopencv2.framework(for Mac OS X)を生成することができます．  
※2.4.xではこの方法でMac OS X用のframework生成できません．
- build_framework.pyのCMakeオプションを編集することで機能をカスタマイズできます．