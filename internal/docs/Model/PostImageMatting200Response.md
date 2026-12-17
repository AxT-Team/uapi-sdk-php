# # PostImageMatting200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | **string** | 实际响应的图片格式。 | [optional]
**height** | **int** | 结果图片的实际高度（像素）。 | [optional]
**image_base64** | **string** | 处理后的结果图片 Base64 字符串（不含 Data URI 前缀，可直接渲染或保存）。 | [optional]
**image_name** | **string** | 结果图片文件名。仅当请求中传入了 image_name 或上传了 file 时才会返回。 | [optional]
**matting_ms** | **float** | 图像抠图推理的耗时，单位毫秒。 | [optional]
**model** | **string** | 本次推理实际命中的分割模型。 | [optional]
**output** | **string** | 实际使用的输出模式。 | [optional]
**width** | **int** | 结果图片的实际宽度（像素）。 | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
