[OpenCV/Python]画像アスペクト比を維持してウィンドウ表示
-----

## 説明
OpenCVのhighguiでは<code>WITH_QT</code>をONにした場合のみ，
画像アスペクト比を維持してウィンドウ表示するフラグ<code>WINDOW_KEEPRATIO</code>が使用できるようになります．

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