opencv_contribを有効にしたopencv2.framework(for iOS)生成方法
-----
## framework生成方法
1. <https://github.com/Itseez/opencv/releases/tag/3.0.0>からOpenCV 3.0のコードを取得して展開する．
1. <https://github.com/Itseez/opencv_contrib/releases/tag/3.0.0>からopencv_contribのコードを取得して展開する．
1. <code>opencv-3.0.0/platforms/ios/build_framework.py</code>を<https://gist.github.com/atinfinity/ccf4fc657c7def583b8e>のbuild_framework.pyに差し替える．
1. ターミナルで以下のコマンドを実行する．<br>
<code>cd ~/\<my_working_directory></code><br>
<code>python opencv-3.0.0/platforms/ios/build_framework.py --contrib opencv_contrib-3.0.0 ios</code><br>
※ビルドが完了するとiosディレクトリにopencv2.frameworkが生成される．

## 使い方
1. 生成したopencv2.frameworkをプロジェクトにインポートする．

## 注意点
<https://github.com/Itseez/opencv/pull/5237>にて公式の開発者と対応を議論中です．<br>
[開発者のコメント](https://github.com/Itseez/opencv/pull/5237#issuecomment-134919390)にもありますが，上記方法を用いた場合はSIFT等のモジュールもopencv2.frameworkに含まれるためご注意ください．<br>
※<code>build_framework.py</code>のbuild_opencvメソッドにあるcmakeargsを編集すれば除外すること可能．

## 備考
筆者は[OpenCV 3.0.0](https://github.com/Itseez/opencv/releases/tag/3.0.0)で動作確認しました．