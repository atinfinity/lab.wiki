このページは<http://opencv.org/opencv-3-0.html>のサマリーを個人的に意訳したページです．また，原文にある内容が全て含まれていない場合があります．

-----

- githubでプルリクエストとして提出された1500以上のパッチをマージしました．
- opencv_contrib (<http://github.com/itseez/opencv_contrib>) リポジトリの追加．新機能の多くはこのリポジトリにあります．<code>opencv_contrib</code>は3.0/masterブランチのみに互換性があります（2.4系には互換性がありません）．<code>opencv_contrib</code>リポジトリをクローンして，<code>-D OPENCV_EXTRA_MODULES_PATH=\<path_to opencv_contrib/modules></code>のオプションを使用して，opencvとopencv_contribを一緒にビルドしてください．

- Intel IPPのサブセット (IPPCV) は商用・非商用問わず無料で利用することができます．