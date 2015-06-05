このページは<http://code.opencv.org/projects/opencv/wiki/ChangeLog>を個人的に意訳したページです．また，原文にある内容が全て含まれていない場合があります．

- [3.0](#3.0)

-----

<a name="3.0"></a>
## 3.0
June, 2015

3.0 rc1から以下の変更点があります．

![](http://code.opencv.org/attachments/949/bug.png)
- <http://code.opencv.org/projects/opencv/issues>で報告された200以上のバグ修正が行われています．これらにはドキュメントやビルドスクリプト，python wrappers，core，imgproc，photo，features2d，objdetect， contribモジュールの修正やパフォーマンス改善などの多くの変更も含みます．

![](http://code.opencv.org/attachments/download/1129)
- pthreadベースのcv::parallel_for_のバックエンド追加しました．そのため，QNX含むPOSIX-compatible OS上でも使用できます．

![](http://code.opencv.org/attachments/960/android_ocv_small.png)
- OpenCV Manager on Androidは完全にJavaで書き直され，OpenCV2.4/3.0の両方をサポートします．

- 残念ながらAndroid上でのnativecameraサポートをドロップしました．そのため，ドキュメント化されていないAPIを使うと安定した動作をしないかもしれません．

![](http://code.opencv.org/attachments/download/1797)
- opencv_contrib/xfeatures2dに対する多くの素晴らしいcontributionをマージしました．
	- DAISY features(Christian Balintからのcontribute)
	- rotation-invariant BRISK descriptorの改善(Gil Leviからのcontribute)
	- LATCH binary descriptor(Gil Leviからのcontribute)

![](http://code.opencv.org/attachments/download/1493)
- 3.0 rcからのpull request（80件以上）をマージしました．