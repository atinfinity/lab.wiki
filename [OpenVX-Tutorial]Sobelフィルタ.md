[OpenVX Tutorial]Sobelフィルタ
-----

## はじめに

## OpenVXのインストール

## プロジェクト設定
### インクルードパス

### ライブラリパス

## サンプルコード
```c++:
#include <VX/vx.h>
#include <VX/vxu.h>
#include <opencv2/core.hpp>
#include <opencv2/imgcodecs.hpp>
#include <stdio.h>

vx_image createImageFromMat(vx_context& context, cv::Mat& mat)
{
    vx_imagepatch_addressing_t src_addr = {
        mat.cols, mat.rows, sizeof(vx_uint8), mat.cols * sizeof(vx_uint8), VX_SCALE_UNITY, VX_SCALE_UNITY, 1, 1 };
    void* src_ptr = mat.data;

    vx_image image = vxCreateImageFromHandle(context, VX_DF_IMAGE_U8, &src_addr, &src_ptr, VX_IMPORT_TYPE_HOST);

    return image;
}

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

int main(int argc, char* argv[])
{
    vx_context context = vxCreateContext();

    cv::Mat srcMat = cv::imread("lena.jpg", cv::IMREAD_GRAYSCALE);
    cv::Mat dstMat(srcMat.size(), srcMat.type());
    vx_image src = createImageFromMat(context, srcMat);

    int width  = srcMat.cols;
    int height = srcMat.rows;

    vx_image dx  = vxCreateImage(context, width, height, VX_DF_IMAGE_S16);
    vx_image dy  = vxCreateImage(context, width, height, VX_DF_IMAGE_S16);
    vx_image mag = vxCreateImage(context, width, height, VX_DF_IMAGE_S16);
    vx_image dst = vxCreateImage(context, width, height, VX_DF_IMAGE_U8);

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

    if(vxuConvertDepth(context, mag, dst, VX_CONVERT_POLICY_WRAP, 0) != VX_SUCCESS)
    {
        fprintf(stderr, "ERROR: failed to do color convert!\n");
        goto error;
    }

    createMatFromImage(dst, dstMat);
    cv::imwrite("lena_sobel.png", dstMat);

error:
    vxReleaseImage(&src);
    vxReleaseImage(&dst);
    vxReleaseImage(&dx);
    vxReleaseImage(&dy);
    vxReleaseImage(&mag);
    vxReleaseContext(&context);
}
```

## 参考URL