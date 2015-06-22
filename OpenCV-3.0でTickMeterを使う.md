OpenCV 3.0でTickMeterを使う
-----

## はじめに
OpenCV 2.4.xでは処理時間を計測する<code>cv::TickMeter</code>というクラスが用意されていたのですが，OpenCV 3.0からこの機能がなくなってしまいました．

## 使い方
- <code>opencv-3.0.0\samples\gpu</code>にあるtick_meter.hppをプロジェクトにコピー
- OpenCV 3.0に同梱されるtick_meter.hppにはバグがあるので修正する（修正方法は後述）
- 使用したいコードで<code>#include "tick_meter.hpp"</code>としてインクルードする

### tick_meter.hppの修正方法
以下のようにtick_meter.hppを変更する．

#### オリジナルのtick_meter.hpp
```C++
double TickMeter::getTimeMicro() const { return (double)getTimeTicks()/cv::getTickFrequency(); }
double TickMeter::getTimeMilli() const { return getTimeMicro()*1e-3; }
double TickMeter::getTimeSec() const { return getTimeMilli()*1e-3; }
```

#### 修正後のtick_meter.hpp
```C++
double TickMeter::getTimeMicro() const { return getTimeMilli()*1e3; }
double TickMeter::getTimeMilli() const { return getTimeSec()*1e3; }
double TickMeter::getTimeSec() const { return getTimeTicks() / cv::getTickFrequency(); }
```