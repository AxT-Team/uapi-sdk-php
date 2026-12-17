# OpenAPI\Client\StatusApi



All URIs are relative to https://uapis.cn, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getStatusInfo()**](StatusApi.md#getStatusInfo) | **GET** /status/info | 获取应用版本信息 |
| [**getStatusOverview()**](StatusApi.md#getStatusOverview) | **GET** /status/overview | 获取公开状态概览 |
| [**getStatusRatelimit()**](StatusApi.md#getStatusRatelimit) | **GET** /status/ratelimit | 限流状态 |
| [**getStatusUsage()**](StatusApi.md#getStatusUsage) | **GET** /status/usage | 获取API端点使用统计 |


## `getStatusInfo()`

```php
getStatusInfo(): \OpenAPI\Client\Model\GetStatusInfo200Response
```

获取应用版本信息

获取 UAPI 后端服务的版本号、Go 版本及运行平台等公开基本信息。

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\StatusApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->getStatusInfo();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StatusApi->getStatusInfo: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\OpenAPI\Client\Model\GetStatusInfo200Response**](../Model/GetStatusInfo200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getStatusOverview()`

```php
getStatusOverview($days): \OpenAPI\Client\Model\GetStatusOverview200Response
```

获取公开状态概览

获取系统整体健康状态、服务状态、接口分类与可用性历史。

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\StatusApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$days = 90; // int | 历史天数（1-90，默认 90）。

try {
    $result = $apiInstance->getStatusOverview($days);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StatusApi->getStatusOverview: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **days** | **int**| 历史天数（1-90，默认 90）。 | [optional] [default to 90] |

### Return type

[**\OpenAPI\Client\Model\GetStatusOverview200Response**](../Model/GetStatusOverview200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getStatusRatelimit()`

```php
getStatusRatelimit($authorization): \OpenAPI\Client\Model\GetStatusRatelimit200Response
```

限流状态

想了解当前服务的运行状态吗？这个接口可以返回关键监控指标。  ## 功能概述 此接口用于查看当前服务状态，包括并发请求数、当前限制值、系统负载等信息，适合管理员排查运行情况。  > [!IMPORTANT] > 此接口为管理接口，需要提供有效的管理员级别API密钥才能访问。  ### 认证方式 请在请求头中添加 `Authorization: Bearer <你的API密钥>`。  > 注意：该接口在 `uapipro` 中属于 `ManagementStatus` 权限，仅限管理密钥（`Authorization: Bearer <management_key>`）调用，普通用户 API Key 无法访问。

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: BearerAuth
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\StatusApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$authorization = Bearer sk-xxx; // string | Bearer类型的API密钥认证头。例如：`Bearer sk-xxx`

try {
    $result = $apiInstance->getStatusRatelimit($authorization);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StatusApi->getStatusRatelimit: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **authorization** | **string**| Bearer类型的API密钥认证头。例如：&#x60;Bearer sk-xxx&#x60; | |

### Return type

[**\OpenAPI\Client\Model\GetStatusRatelimit200Response**](../Model/GetStatusRatelimit200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getStatusUsage()`

```php
getStatusUsage($path): \OpenAPI\Client\Model\GetStatusUsage200Response
```

获取API端点使用统计

想知道哪个API接口最受欢迎吗？这个接口提供了详细的“账单”。  ## 功能概述 此接口用于获取每个API端点（Endpoint）的使用情况统计。你可以查询所有端点的列表，也可以通过 `path` 参数指定查询某一个特定端点。返回信息包括调用次数和平均处理时长

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\StatusApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$path = /api/v1/image/motou; // string | （可选）如果你想查询某个特定的端点，请提供它的路径，例如 '/api/v1/image/motou'。如果留空，则返回所有端点的统计列表。

try {
    $result = $apiInstance->getStatusUsage($path);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StatusApi->getStatusUsage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **path** | **string**| （可选）如果你想查询某个特定的端点，请提供它的路径，例如 &#39;/api/v1/image/motou&#39;。如果留空，则返回所有端点的统计列表。 | [optional] |

### Return type

[**\OpenAPI\Client\Model\GetStatusUsage200Response**](../Model/GetStatusUsage200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
