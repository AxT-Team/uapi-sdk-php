# OpenAPI\Client\BillingApi



All URIs are relative to https://uapis.cn, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getBillingBalance()**](BillingApi.md#getBillingBalance) | **GET** /billing/balance | 查询账户余额与配额快照 |


## `getBillingBalance()`

```php
getBillingBalance(): \OpenAPI\Client\Model\GetBillingBalance200Response
```

查询账户余额与配额快照

使用 API Key 查询当前账户余额、积分与配额桶快照；匿名请求时返回当前访客 IP 的免费月度配额快照。

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\BillingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->getBillingBalance();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BillingApi->getBillingBalance: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\OpenAPI\Client\Model\GetBillingBalance200Response**](../Model/GetBillingBalance200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
