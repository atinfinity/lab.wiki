OpenCV 3.0でTickMeterを使う
-----

## はじめに
OpenCV 2.4.xでは処理時間を計測する<code>cv::TickMeter</code>というクラスが用意されていたのですが，OpenCV 3.0からこの機能がなくなってしまいました．

## 使い方
- <code>opencv-3.0.0\samples\gpu</code>にあるtick_meter.hppをプロジェクトにコピー
- tick_meter.hppにはバグがあるので修正する（修正方法は後述）
- 使用したいコードで<code>#include "tick_meter.hpp"</code>とする