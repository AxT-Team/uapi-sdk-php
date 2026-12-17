# OpenAPI\Client\AIModelsApi



All URIs are relative to https://uapis.cn, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAiModels()**](AIModelsApi.md#getAiModels) | **GET** /ai/models | 查询 AI 模型列表 |


## `getAiModels()`

```php
getAiModels($q, $provider, $type, $modality, $capability, $sort, $order, $page, $limit): \OpenAPI\Client\Model\GetAiModels200Response
```

查询 AI 模型列表

想要在你的 AI 应用里做一个动态的“模型选择器”？或者想对比一下市面上各类大模型的参数和计费价格？这个接口帮你一网打尽全网主流的 AI 模型信息。  ## 功能概述 调用此接口，即可获取全网主流 AI 模型的详细名录。不仅包含模型的 ID、名称和所属厂商，还详细标注了该模型支持的输入/输出模态（文本、图像、文件等）以及进阶能力（如深度推理 Reasoning、工具调用 Tools）。  **多维度的筛选与排序** 你可以通过参数对庞大的模型库进行精准过滤。例如，只筛选 `deepseek` 厂商的模型，或者只看支持 `image` 视觉模态的模型；同时还支持按模型发布时间或上下文窗口大小进行排序。  **分页与数量控制** 如果需要完整拉取，可以直接将 `limit` 设为 `0`（默认值）。若仅作展示测试，推荐设定合理的 `limit` 数值。

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\AIModelsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$q = 'q_example'; // string | 全局模糊搜索关键词，支持匹配模型 ID、名称、厂商或模型描述。
$provider = deepseek; // string | 按模型所属厂商过滤。支持逗号分隔多选，例如 `deepseek,openai`。查看[全部支持厂商](#enum-list)。
$type = 'type_example'; // string | 按模型的基础用途类型过滤。
$modality = 'modality_example'; // string | 按模型支持的模态过滤。只要模型的输入或输出支持该模态即算命中。
$capability = 'capability_example'; // string | 按模型支持的进阶功能能力过滤。
$sort = 'sort_example'; // string | 排序字段。不传则使用系统默认排序。
$order = 'order_example'; // string | 排序方向。
$page = 1; // int | 当前请求的页码。默认为 1。
$limit = 100; // int | 单次返回的最大数量。范围 0 - 5000。默认值为 0，表示不做分页限制，直接返回全部。

try {
    $result = $apiInstance->getAiModels($q, $provider, $type, $modality, $capability, $sort, $order, $page, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIModelsApi->getAiModels: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **q** | **string**| 全局模糊搜索关键词，支持匹配模型 ID、名称、厂商或模型描述。 | [optional] |
| **provider** | **string**| 按模型所属厂商过滤。支持逗号分隔多选，例如 &#x60;deepseek,openai&#x60;。查看[全部支持厂商](#enum-list)。 | [optional] |
| **type** | **string**| 按模型的基础用途类型过滤。 | [optional] |
| **modality** | **string**| 按模型支持的模态过滤。只要模型的输入或输出支持该模态即算命中。 | [optional] |
| **capability** | **string**| 按模型支持的进阶功能能力过滤。 | [optional] |
| **sort** | **string**| 排序字段。不传则使用系统默认排序。 | [optional] |
| **order** | **string**| 排序方向。 | [optional] |
| **page** | **int**| 当前请求的页码。默认为 1。 | [optional] [default to 1] |
| **limit** | **int**| 单次返回的最大数量。范围 0 - 5000。默认值为 0，表示不做分页限制，直接返回全部。 | [optional] [default to 0] |

### Return type

[**\OpenAPI\Client\Model\GetAiModels200Response**](../Model/GetAiModels200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
