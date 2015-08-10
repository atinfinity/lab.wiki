[OpenCV/Python]OpenCVを使ったラベリング
-----

## サンプルコード
```Python
import cv2
import numpy as np
import copy
import random
import sys

if __name__ == "__main__":
    src = cv2.imread("src.png", cv2.IMREAD_COLOR)
    dst = copy.copy(src)
    if src is None:
        print("Failed to load image file.")
        sys.exit(1)

    height, width, channels = src.shape[:3]
    gray = cv2.cvtColor(src, cv2.COLOR_BGR2GRAY)
    ret, bin = cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY | cv2.THRESH_OTSU)
    nLabels, labelImage = cv2.connectedComponents(bin)

    colors = []
    for i in range(1, nLabels + 1):
        colors.append(np.array([random.randint(0, 255), random.randint(0, 255), random.randint(0, 255)]))

    for y in range(0, height):
        for x in range(0, width):
            if labelImage[y, x] > 0:
                dst[y, x] = colors[labelImage[y, x]]
            else:
                dst[y, x] = [0, 0, 0]

    cv2.namedWindow("Source", cv2.WINDOW_AUTOSIZE)
    cv2.imshow("Source", src)
    cv2.namedWindow("Connected Components", cv2.WINDOW_AUTOSIZE)
    cv2.imshow("Connected Components", dst)

    cv2.waitKey(0)
    cv2.destroyAllWindows()
```

### 実行例
| ![入力画像](http://atinfinity.info/opencv/sample/python/labeling_sample/src.png "入力画像")|
|:--:|
| 入力画像 |

| ![出力画像](http://atinfinity.info/opencv/sample/python/labeling_sample/dst.png "出力画像") |
|:--:|
| 出力画像 |

## 備考
筆者は以下の環境で動作確認しました．
- [OpenCV 3.0.0](https://github.com/Itseez/opencv/releases/tag/3.0.0)
- Python 3.4.3 64bit