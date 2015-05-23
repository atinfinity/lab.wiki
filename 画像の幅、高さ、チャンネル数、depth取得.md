画像の幅、高さ、チャンネル数、depth取得
-----

## サンプルコード
```Python
import cv2

if __name__ == "__main__":
    img = cv2.imread("lena.jpg", cv2.IMREAD_UNCHANGED)

    ## カラーとグレースケールで場合分け
    if len(img.shape) == 3:
        height, width, channels = img.shape[:3]
    else:
        height, width = img.shape[:2]
        channels = 1

    ## 取得結果（幅，高さ，チャンネル数，depth）を表示
    print "width: " + str(width)
    print "height: " + str(height)
    print "channels: " + str(channels)
    print "dtype: " + str(img.dtype)
```