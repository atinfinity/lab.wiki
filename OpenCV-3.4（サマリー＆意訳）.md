このページは<http://opencv.org/opencv-3-4.html>のサマリーを個人的に意訳したページです．また，原文にある内容が全て含まれていない場合があります．

-----
## OpenCV 3.4
Dec 23, 2017

<div align="center">
<img src=https://opencv.org/assets/news/opencv_ny.jpg "">
</div>

私達はクリスマスと新年の祝日を迎える前に最新で最高のOpenCV 3.4を発表でき大変嬉しく思います．

## 変更点
* dnnモジュールのさらなる改善点として，faster R-CNNサポート，JavaScriptバインディング，OpenCL実装による高速化などがあります．
* コンパイル済みのOpenCLカーネルバイナリのオンディスクキャッシュとマニュアルローディングを実装しました．このことにより，多くのアプリケーションのOpenCL初期化時間を大幅に短縮し，JITコンパイラを使用しない組み込みプラットフォーム上でもOpenCL実装を実行できるようにします．