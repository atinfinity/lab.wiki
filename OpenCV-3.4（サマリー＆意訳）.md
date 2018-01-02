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
* さらにbit-exactアルゴリズムが実装されました．新しい8ビットバイリニアのリサイズは，さまざまなプラットフォームにわたって複雑なコンピュータビジョンパイプラインの安定した基盤を構築します．
* もう1つのGSoCプロジェクトである新しい背景差分アルゴリズムの実装が追加，統合されました．
* OpenCV 3.3.1以降，250件近くのパッチがマージされ，200件以上のissueがクローズされました．

OpenCV 3.4の変更点や新機能の詳細については<https://github.com/opencv/opencv/wiki/ChangeLog#version34>を参照ください．

## コントリビューター
git logに基づいてコントリビューターのリストを以下に示します：

### opencv
Alexander Alekhin, Dmitry Kurtaev, Maksim Shabunin, Li Peng, elenagvo, Vitaly Tuzov, Suleyman TURKMEN, catree, Tomoaki Teshima, Sayed Adel, LaurentBerger, Vladislav Sovrasov, Wu Zhiwen, Pavel Rojtberg, Rostislav Vasilikhin, Vadim Pisarevsky, tribta, Bhanudutta, Fakabbir Amin, Mattia Rizzolo, Ryan Fox, Shinya Ishikawa, berak, dtmoodie, Akhilesh Kumar, Alexander Nesterov, Alexander Rybnikov, Amro, Andrey Smorodov, Arthur Pastel, Cartucho, Christof Kaufmann, David Geldreich, Elena Gvozdeva, Florian Echtler, Hamdi Sahloul, Haritha, Iago Suárez, Igor Wodiany, Ivan Pozdeev, Jacob MacRitchie, James Perkins, Jcrist99, Jiri Horner, Jonathan Viney, Juha Reunanen, KUANG Fangjun, Mikhail Paulyshka, Muhammad Abdullah, Nickola, Pushkal Katara, Riyuzakii, Roman Cattaneo, Shresth Verma, Simon Guo, Wei Hao, Wu, Zhiwen, alessandro faria, gdkessler, klchang, woody.chow, wxzs5, zhijackchen, zhongwuzw

### opencv_contrib
sghoshcvc, Vladislav Sovrasov, Alexander Alekhin, Vitaly Tuzov, berak, Hamdi Sahloul, Maksim Shabunin, Pavel Rojtberg, Suman Ghosh, LaurentBerger, Leonardo BrÃ¡s, Suleyman TURKMEN, Adam Gradzki, Anup Parikh, Dmitry Kurtaev, Egor Pugin, Leonardo lontra, Oleg Kalachev, Vladislav Samsonov, cDc, fiammante, klchang, kurnianggoro, kushalvyaskv, sukhad-app