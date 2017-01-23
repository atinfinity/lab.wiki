OpenCVのissueを出す前に
-----

## はじめに
* ビルドできない
* 動作がおかしい

## ビルドできない
1. 既知の問題かどうかを調べる
  * masterブランチでも再現するか確認する
  * https://github.com/opencv/opencv/issues で同様の問題がないか探す
  * http://answers.opencv.org で同様の問題がないか探す
1. issueを出すための情報収集<br>以下の情報を整理する
  * OpenCVバージョン
  * OS
  * コンパイラ
  * エラーメッセージ
  * CMakeオプション（CMakeで生成された<code>CMakeCache.txt</code>を提出してもよい）
  * etc...
1. issue発行
  * 2. の情報をもとに https://github.com/opencv/opencv/issues にてissueを発行

## 動作がおかしい
1. 既知の問題かどうかを調べる
  * masterブランチでも再現するか確認する
  * https://github.com/opencv/opencv/issues で同様の問題がないか探す
  * http://answers.opencv.org で同様の問題がないか探す
1. issueを出すための情報収集<br>以下の情報を整理する
  * OpenCVバージョン
  * OS
  * コンパイラ
  * エラーメッセージ
  * CMakeオプション（CMakeで生成された<code>CMakeCache.txt</code>を提出してもよい）
  * 現象を再現させるための情報（再現手順、再現コード、再現データ）
  * etc...
1. issue発行
  * 2. の情報をもとに https://github.com/opencv/opencv/issues にてissueを発行