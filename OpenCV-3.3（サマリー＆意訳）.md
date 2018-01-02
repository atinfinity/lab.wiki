このページは<http://opencv.org/opencv-3-3.html>のサマリーを個人的に意訳したページです．また，原文にある内容が全て含まれていない場合があります．

-----

# OpenCV 3.3
Aug 3, 2017<br><br>

## 変更点
* OpenCV 3.3の主なニュースは，DNNモジュールをopencv_contribからメインリポジトリに昇格させ，それを改善し最適化したことです．そのため，外部BLASの実装はもう必要としません．GPU向けとしてHalide(<http://halide-lang.org>)を用いた実験的なDNNのアクセラレーションがあります．
* <code>ENABLE_CXX11</code>フラグを使用することでOpenCVをC++11ライブラリとしてビルドできるようになりました．また，C++11プログラマーのためにいくつかの優れた機能が追加されました．
* 「dynamic dispatching」と呼ばれる機能によってOpenCVのデフォルトビルドでAVX/AVX2/SSE4.xの最適化が有効になりました．DNNモジュールにはAVX/AVX2の最適化が行われています．
* Intel Media SDKによってハードウェアアクセラレーションによるビデオのエンコード/デコードがvideoioモジュールで利用できるようになりました．MPEG1/2およびH.264がサポートされています．
* IPPICVが2015.12から2017.2にアップグレードされ，coreモジュールとimgprocモジュールのパフォーマンステストでは約15％高速になりました．
* OpenCV 3.2から716のPull Requestがマージされ，588のissueがcloseとなりました．さらに、いくつかの静的解析ツールを使用して検出された問題を修正しました．そのため，OpenCV 3.3は非常に安定かつ信頼できるリリースになっていることでしょう．

OpenCV 3.3の変更点や新機能の詳細については<https://github.com/opencv/opencv/wiki/ChangeLog#version33>を参照ください．

## コントリビューター
いつものようにライブラリに貢献した皆様に感謝したいと思います！git logに基づいてコントリビューターのリストを以下に示します：

### opencv
Alexander Alekhin, Vladislav Sovrasov, Tomoaki Teshima, Vitaly Tuzov, Maksim Shabunin, Fangjun KUANG, chacha21, LaurentBerger, berak, Rostislav Vasilikhin, catree, dkurt, Matthias Grundmann, Pavel Rojtberg, Pyotr Chekmaryov, Vadim Pisarevsky, Woody Chow, Aleksandr Rybnikov, atinfinity, Hamdi Sahloul, vskarlsruhe, Jiri Horner, KUANG, Fangjun, Michele Cancilla, StevenPuttemans, Dal Rupnik, Naba Kumar, Pavel Vlasov, chrizandr, saskatchewancatch, Claudio, Jaime O. Rios, Peter Würtz, PkLab.net, Suleyman TURKMEN, Wenju He, Yuriy Solovyov, abratchik, nnorwitz, oulenz, Alexander Broemmer, Artem Lukoyanov, Chaoshuai Lu, Drew Hintz, Kerry Billingham, LukeZhu, Matt Bennett, Philipp Hasper, Rink Springer, Sergiu Deitsch, Tetragramm, Tong Ke, Utkarsh Sinha, jveitchmichaelis, lewisjb, mshabunin, tribta, utibenkei, ville-v, ziggy90127, Adeel, Adeel Ahmad, Alessandro Gentilini, Alexander Duda, Amro, André Mewes, Anupam Sobti, Arek, Arkadiusz Raj, Arnaud Brejeon, BadrinathS, Bragadeesh, Brian Armstrong, Bryce Evans, Cartucho, Christof Kaufmann, David Carlier, Dinar, Dinar Ahmatnurov, Dmitry Kurtaev, Duncan Barber, Egor Pugin, Fernando Iglesias Garcia, Frank de Brabander, Gabriel B. Nunes, Guilherme William Guedes, Hans Gaiser, Ilija Puaca, Ismo Puustinen, James Clarke, Jejos, Jeremy Maitin-Shepard, Jinay Patel, Jiří Sejkora, Jon Eyolfson, Jose Gómez, Juha Reunanen, Julian Exner, Julian Tanke, Kene Udeh, Kuan-Yi Li, Kyle Fleming, Lorena García, Louie Helm, Mark Szumowski, Martin Ganeff, Neil Shipp, Neio Zhou, Nicholas Nadeau, Ninad P.Chaudhari, Paolo Perkovic, Pascal Thomet, Patrik Huber, Piotr Semenov, PkLab, Raj Natarajan, Robert Bragg, Robin Chavignat, Ryan Pavlik, Ryuhei Mori, Sadika Sumanapala, Satoshi Tanaka, Sergey, Shuyu Liang, Sixela David, Steve, Steven Puttemans, Tim King, Tony Lian, Tony Theodore, Vadzim Piatrou, Werner Palfinger, Yakun Wang, Yuval Langer, Zhiwei Su, brian-armstrong-discord, cDc, cclauss, daB0bby, gylns, hailong-wang, huangqinjin, insoow, ionut, jexner, jqly, krishraghuram, kvaghel1, likan999, logic1988, mrquorr, mschoeneck, msk-repo01, n001519, neok-m4700, orisano, puqeko, q, remi, rmensing, sovrasov, umbraclet16, vartenkov, wykvictor, wzw, xuning0, ylemkimon, zongwave

### opencv_contrib
Vladislav Sovrasov, Alexander Alekhin, Aleksandr Rybnikov, Hamdi Sahloul, dkurt, Vadim Pisarevsky, berak, LaurentBerger, Maksim Shabunin, Balint Cristian, arrybn, Dmitry Kurtaev, Li Peng, Pavel Rojtberg, Pavel Vlasanek, Philipp Hasper, Suleyman TURKMEN, jexner, Kumataro, Steven Puttemans, Vladislav Samsonov, Woody Chow, atinfinity, lhelontra, mshabunin, np-csu, olivierpascal, Diego, Edgar Riba, Erik Sandrén, Erwan Normand, Haaris, Jcrist99, Jeremy Nicola, Julian Exner, Justin Hotchkiss Palermo, Kiran Pradeep, Leonardo lontra, Lorena García, Max-Wang, Natsuki Kawai, Rostislav Vasilikhin, Sergey, StevenPuttemans, Tham, Yorwba, Yuriy Obukh, abratchik, catree, goldstar616, logic1988, nyanp, oqtvs, saskatchewancatch, szk1509, utibenkei

## ダウンロード
最新バージョンは[SourceForge](https://sourceforge.net/projects/opencvlibrary/)と[GitHub](https://github.com/opencv/opencv/releases/tag/3.3.0)から入手できます

- Windows 自己展開アーカイブ: [sourceforge](https://sourceforge.net/projects/opencvlibrary/files/opencv-win/3.3.0/opencv-3.3.0-vc14.exe/download)
- iOS framework: [sourceforge](https://sourceforge.net/projects/opencvlibrary/files/opencv-ios/3.3.0/opencv-3.3.0-ios-framework.zip/download)
- Android SDK: [sourceforge](https://sourceforge.net/projects/opencvlibrary/files/opencv-android/3.3.0/opencv-3.3.0-android-sdk.zip/download)
- 全プラットフォームのソースコードはGitHubからダウンロードできます．: [zip](https://github.com/opencv/opencv/archive/3.3.0.zip)形式，[tar.gz](https://github.com/opencv/opencv/archive/3.3.0.tar.gz)形式