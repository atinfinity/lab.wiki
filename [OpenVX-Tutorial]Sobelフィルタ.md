[OpenVX Tutorial]Sobelフィルタ
-----

## はじめに

## OpenVXのインストール

## プロジェクト設定
### インクルードパス

### ライブラリパス

## サンプルコード
```c++:
// OpenVXのヘッダ
#include <VX/vx.h>
#include <VX/vxu.h>

// OpenCVのヘッダ
#include <opencv2/core.hpp>
#include <opencv2/imgcodecs.hpp>

#include <stdio.h>

// Mat型データからvx_image型データを生成するヘルパー関数（自作）
vx_image createImageFromMat(vx_context& context, cv::Mat& mat);

// vx_image型データからMat型データを生成するヘルパー関数（自作）
vx_status createMatFromImage(vx_image& image, cv::Mat& mat);

int main(int argc, char* argv[])
{
    // コンテキスト生成
    vx_context context = vxCreateContext();

    // 画像読み込み
    cv::Mat srcMat = cv::imread("lena.jpg", cv::IMREAD_GRAYSCALE);
    cv::Mat dstMat(srcMat.size(), srcMat.type());

    // Mat型データからvx_image型データを生成するヘルパー関数（自作）
    vx_image src = createImageFromMat(context, srcMat);

    int width  = srcMat.cols;
    int height = srcMat.rows;

    // vx_image型変数の定義
    vx_image dx  = vxCreateImage(context, width, height, VX_DF_IMAGE_S16);
    vx_image dy  = vxCreateImage(context, width, height, VX_DF_IMAGE_S16);
    vx_image mag = vxCreateImage(context, width, height, VX_DF_IMAGE_S16);
    vx_image dst = vxCreateImage(context, width, height, VX_DF_IMAGE_U8);

    // Sobelフィルタの適用
    if(vxuSobel3x3(context, src, dx, dy) != VX_SUCCESS)
    {
        fprintf(stderr, "ERROR: failed to do sobel!\n");
        goto error;
    }

    if(vxuMagnitude(context, dx, dy, mag) != VX_SUCCESS)
    {
        fprintf(stderr, "ERROR: failed to do magnitude!\n");
        goto error;
    }

    // depth変換（VX_DF_IMAGE_S16→VX_DF_IMAGE_U8）
    if(vxuConvertDepth(context, mag, dst, VX_CONVERT_POLICY_WRAP, 0) != VX_SUCCESS)
    {
        fprintf(stderr, "ERROR: failed to do color convert!\n");
        goto error;
    }

    // vx_image型データからMat型データを生成するヘルパー関数（自作）
    createMatFromImage(dst, dstMat);

    // 結果の保存
    cv::imwrite("lena_sobel.png", dstMat);

error:
    // vx_image型変数の解放
    vxReleaseImage(&src);
    vxReleaseImage(&dst);
    vxReleaseImage(&dx);
    vxReleaseImage(&dy);
    vxReleaseImage(&mag);

    // コンテキストの解放
    vxReleaseContext(&context);
}

// Mat型データからvx_image型データを生成するヘルパー関数（自作）
vx_image createImageFromMat(vx_context& context, cv::Mat& mat)
{
    vx_imagepatch_addressing_t src_addr = {
        mat.cols, mat.rows, sizeof(vx_uint8), mat.cols * sizeof(vx_uint8), VX_SCALE_UNITY, VX_SCALE_UNITY, 1, 1 };
    void* src_ptr = mat.data;

    vx_image image = vxCreateImageFromHandle(context, VX_DF_IMAGE_U8, &src_addr, &src_ptr, VX_IMPORT_TYPE_HOST);

    return image;
}

// vx_image型データからMat型データを生成するヘルパー関数（自作）
vx_status createMatFromImage(vx_image& image, cv::Mat& mat)
{
    vx_status status = VX_SUCCESS;
    vx_uint8 *ptr = NULL;

    vx_rectangle_t rect;
    vxGetValidRegionImage(image, &rect);
    vx_imagepatch_addressing_t addr = {
        mat.cols, mat.rows, sizeof(vx_uint8), mat.cols * sizeof(vx_uint8), VX_SCALE_UNITY, VX_SCALE_UNITY, 1, 1 };

    status = vxAccessImagePatch(image, &rect, 0, &addr, (void **)&ptr, VX_READ_ONLY);
    mat.data = ptr;

    return status;
}
```

## 参考URL