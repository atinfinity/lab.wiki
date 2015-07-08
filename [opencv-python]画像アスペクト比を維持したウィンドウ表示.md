[OpenCV/Python]画像アスペクト比を維持したウィンドウ表示
-----

## 説明
namedWindowの第2引数に<code>WINDOW_NORMAL</code>というフラグを付与することで，ユーザからウィンドウサイズを変更することができるようになります．さらに，<code>WITH_QT=ON</code>の場合のみですが，画像アスペクト比を維持してウィンドウ表示するためのフラグ<code>WINDOW_KEEPRATIO</code>が使用できるようになります．

これらのフラグを併用することで，ユーザのウィンドウサイズ変更に追従してアスペクト比を維持した画像表示を行うことができます．

詳細は[公式APIドキュメントの説明](http://docs.opencv.org/3.0.0/d7/dfc/group__highgui.html#ga5afdf8410934fd099df85c75b2e0888b)を参照ください．

## サンプルコード
```Python
import cv2
import sys

if __name__ == "__main__":
    img = cv2.imread("lena.jpg", cv2.IMREAD_UNCHANGED)

    if img is None:
        print("Failed to load image file.")
        sys.exit(1)

    cv2.namedWindow("image", cv2.WINDOW_KEEPRATIO | cv2.WINDOW_NORMAL)
    cv2.imshow("image", img)
    cv2.waitKey(0)
    cv2.destroyAllWindows()
```

## 備考
筆者は以下の環境で動作確認しました．
- [OpenCV 3.0.0](https://github.com/Itseez/opencv/releases/tag/3.0.0)
- Python 3.4.3 64bit