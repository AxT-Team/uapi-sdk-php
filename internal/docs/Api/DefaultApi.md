# OpenAPI\Client\DefaultApi



All URIs are relative to https://uapis.cn, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getSearchEngines()**](DefaultApi.md#getSearchEngines) | **GET** /search/engines | 搜索引擎配置 |
| [**getSensitiveWordAnalyzeQuery()**](DefaultApi.md#getSensitiveWordAnalyzeQuery) | **GET** /sensitive-word/analyze-query | 敏感词分析 (GET) |
| [**postExecutionRun()**](DefaultApi.md#postExecutionRun) | **POST** /execution/run | 在线运行代码 |
| [**postSearchAggregate()**](DefaultApi.md#postSearchAggregate) | **POST** /search/aggregate | 智能搜索 |
| [**postSensitiveWordAnalyze()**](DefaultApi.md#postSensitiveWordAnalyze) | **POST** /sensitive-word/analyze | 分析敏感词 |
| [**postSensitiveWordQuickCheck()**](DefaultApi.md#postSensitiveWordQuickCheck) | **POST** /text/profanitycheck | 敏感词检测（快速） |


## `getSearchEngines()`

```php
getSearchEngines(): \OpenAPI\Client\Model\GetSearchEngines200Response
```

搜索引擎配置

获取搜索功能的详细信息，包括支持的能力、参数限制和使用说明。  ## 功能概述  此接口返回搜索功能的完整配置信息，你可以用它来： - 了解当前可用的搜索能力（如站内搜索、文件类型过滤等） - 获取参数的默认值和限制范围 - 查看当前配置版本和可用状态  适合在应用初始化时调用，或用于动态配置搜索界面。

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\DefaultApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->getSearchEngines();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getSearchEngines: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\OpenAPI\Client\Model\GetSearchEngines200Response**](../Model/GetSearchEngines200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSensitiveWordAnalyzeQuery()`

```php
getSensitiveWordAnalyzeQuery($keyword): \OpenAPI\Client\Model\PostSensitiveWordAnalyze200Response
```

敏感词分析 (GET)

通过URL查询参数分析单个关键词，便于GET请求调用。

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\DefaultApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$keyword = 喵; // string | 要分析的关键词，最长1,000字符。

try {
    $result = $apiInstance->getSensitiveWordAnalyzeQuery($keyword);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getSensitiveWordAnalyzeQuery: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyword** | **string**| 要分析的关键词，最长1,000字符。 | |

### Return type

[**\OpenAPI\Client\Model\PostSensitiveWordAnalyze200Response**](../Model/PostSensitiveWordAnalyze200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postExecutionRun()`

```php
postExecutionRun($post_execution_run_request): \OpenAPI\Client\Model\PostExecutionRun200Response
```

在线运行代码

想给你的编程学习网站、算法刷题平台或者聊天机器人加一个“在线运行代码”的功能？这个接口为你提供了一个安全、隔离的云端代码执行环境。  ## 功能概述 提交一段源代码，指定对应的编程语言（支持 Python、JS、C/C++、Go 等），系统会在云端沙盒中编译并执行它，随后返回完整的标准输出（`stdout`）、标准错误（`stderr`）以及程序的运行耗时和退出状态。  **灵活的输入控制** 你可以通过 `stdin` 参数，向用户程序传递所需的标准输入流，完美支持算法题的用例测试场景。  **安全受控的网络策略** 代码默认在断网的封闭环境下运行（`offline` 模式）。如果用户的代码需要拉取外部数据，你可以开启 `public` 模式，并严格限制允许访问的公网主机（如 `api.github.com`）和端口，从根源上杜绝恶意网络探测；也可以使用 `internal` 模式自由访问网络。  **第三方库运行包** 通过 `packs` 参数可以为代码加载常用第三方库（如 Python 的 `requests`、Node 的 `axios` 等），开箱即用，无需安装。  ## 使用须知 > [!IMPORTANT] > 接口返回 HTTP `200` 仅仅代表“云端成功接收并跑完了这个任务”，**并不代表用户的代码成功运行**。请务必在前端业务逻辑中，严格依靠响应体内的 `status` 字段来判断结果（`success` 为成功，其余可能为 `compile_error`、`runtime_error` 或 `timeout`）。  **容量限制**： - 传入的源代码（`code`）以及标准输入（`stdin`）最大均不可超过 65536 字节（按 UTF-8 编码计算）。 - 执行超时时间最高可设置为 30000 毫秒（30秒）。

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: BearerAuth
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\DefaultApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_execution_run_request = new \OpenAPI\Client\Model\PostExecutionRunRequest(); // \OpenAPI\Client\Model\PostExecutionRunRequest | 包含了编程语言、源代码主体及各项执行策略参数。必须采用严格 JSON 格式校验。

try {
    $result = $apiInstance->postExecutionRun($post_execution_run_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->postExecutionRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_execution_run_request** | [**\OpenAPI\Client\Model\PostExecutionRunRequest**](../Model/PostExecutionRunRequest.md)| 包含了编程语言、源代码主体及各项执行策略参数。必须采用严格 JSON 格式校验。 | |

### Return type

[**\OpenAPI\Client\Model\PostExecutionRun200Response**](../Model/PostExecutionRun200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postSearchAggregate()`

```php
postSearchAggregate($post_search_aggregate_request): \OpenAPI\Client\Model\PostSearchAggregate200Response
```

智能搜索

想在你的应用中集成搜索功能？这个接口可以帮你轻松实现实时网页搜索。  ## 功能概述  UAPI Pro Search 可以根据查询内容返回更相关的搜索结果。你可以用它搜索任何关键词，也可以限定在特定网站或特定文件类型中搜索。  - **实时网页搜索**: 毫秒级响应，快速返回搜索结果 - **智能排序**: 根据查询内容返回更相关的结果 - **时间排序**: 支持按发布时间排序，获取最新内容 - **时间范围过滤**: 支持按天/周/月/年过滤结果 - **站内搜索**: 支持 `site:` 操作符，在指定网站内搜索 - **文件类型过滤**: 支持 `filetype:` 操作符，快速找到 PDF、Word 等特定格式文件

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\DefaultApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$post_search_aggregate_request = new \OpenAPI\Client\Model\PostSearchAggregateRequest(); // \OpenAPI\Client\Model\PostSearchAggregateRequest

try {
    $result = $apiInstance->postSearchAggregate($post_search_aggregate_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->postSearchAggregate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_search_aggregate_request** | [**\OpenAPI\Client\Model\PostSearchAggregateRequest**](../Model/PostSearchAggregateRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\PostSearchAggregate200Response**](../Model/PostSearchAggregate200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postSensitiveWordAnalyze()`

```php
postSensitiveWordAnalyze($post_sensitive_word_analyze_request): \OpenAPI\Client\Model\PostSensitiveWordAnalyze200Response
```

分析敏感词

分析单个或多个关键词的敏感程度，返回标准化风险标签与置信度结果。  ## 功能概述  - **风险分析**: 结合文本内容给出语义层面的风险判断。 - **响应稳定**: 兼顾高频调用场景下的处理效率和响应速度。 - **并发支持**: 支持批量并发处理，单次最多可分析100个关键词。 - **输入限制**: 单条关键词最多 1,000 字符，总字符数最多 20,000。 - **标准标签**: 返回 `label` 字段，明确区分 `sensitive` 与 `normal`。 - **分类清晰**: 返回 `category` 字段，用于标识具体风险类别。 - **置信度输出**: 返回 `confidence` 字段，范围为0.0到1.0。  ## 响应字段说明  | 字段 | 类型 | 说明 | |------|------|------| | `results` | array | 分析结果对象的数组。 | | `results[].k` | string | 您在请求中提供的原始关键词。 | | `results[].label` | string | 核心判断字段：`sensitive`(敏感)、`normal`(正常)。 | | `results[].category` | string | 风险分类：`safe`(安全)、`threat`(威胁)、`porn`(色情)、`fraud`(欺诈)、`insult`(辱骂)、`political`(政治敏感)。 | | `results[].confidence` | number | 当前分类的置信度，范围0.0到1.0。 | | `total` | integer | 本次请求成功分析的关键词总数。 |

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\DefaultApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$post_sensitive_word_analyze_request = new \OpenAPI\Client\Model\PostSensitiveWordAnalyzeRequest(); // \OpenAPI\Client\Model\PostSensitiveWordAnalyzeRequest | 包含待检测关键词 `keyword` 的 JSON 对象。最长 1,000 字符。

try {
    $result = $apiInstance->postSensitiveWordAnalyze($post_sensitive_word_analyze_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->postSensitiveWordAnalyze: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_sensitive_word_analyze_request** | [**\OpenAPI\Client\Model\PostSensitiveWordAnalyzeRequest**](../Model/PostSensitiveWordAnalyzeRequest.md)| 包含待检测关键词 &#x60;keyword&#x60; 的 JSON 对象。最长 1,000 字符。 | |

### Return type

[**\OpenAPI\Client\Model\PostSensitiveWordAnalyze200Response**](../Model/PostSensitiveWordAnalyze200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postSensitiveWordQuickCheck()`

```php
postSensitiveWordQuickCheck($post_sensitive_word_quick_check_request): \OpenAPI\Client\Model\PostSensitiveWordQuickCheck200Response
```

敏感词检测（快速）

在你的社区或应用中，需要过滤不适合展示的内容时，这个接口可以帮你快速完成检测。  ## 功能概述  这个接口可以识别文本中的敏感词，并返回是否命中、命中词列表等结果，适合用于评论区、社区、论坛和内容发布场景。  ### 主要特性  - **快速检测**：能够一次处理整段文本中的多个命中内容 - **简繁体支持**：支持简体中文、繁体中文和混合文本检测 - **结果直观**：返回清晰的检测结果，方便直接接入审核流程 - **响应稳定**：适合日常内容审核和批量检查场景  无论是论坛、社交平台还是评论系统，这个接口都能帮你快速构建内容审核功能。

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\DefaultApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$post_sensitive_word_quick_check_request = new \OpenAPI\Client\Model\PostSensitiveWordQuickCheckRequest(); // \OpenAPI\Client\Model\PostSensitiveWordQuickCheckRequest | 包含待检测文本 'text' 的JSON对象

try {
    $result = $apiInstance->postSensitiveWordQuickCheck($post_sensitive_word_quick_check_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->postSensitiveWordQuickCheck: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_sensitive_word_quick_check_request** | [**\OpenAPI\Client\Model\PostSensitiveWordQuickCheckRequest**](../Model/PostSensitiveWordQuickCheckRequest.md)| 包含待检测文本 &#39;text&#39; 的JSON对象 | |

### Return type

[**\OpenAPI\Client\Model\PostSensitiveWordQuickCheck200Response**](../Model/PostSensitiveWordQuickCheck200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
