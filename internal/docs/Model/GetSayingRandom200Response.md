# # GetSayingRandom200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**author** | **string** | 作者或说话者。 | [optional]
**authorinfo** | [**\OpenAPI\Client\Model\GetSayingRandom200ResponseOneOfAuthorinfo**](GetSayingRandom200ResponseOneOfAuthorinfo.md) |  | [optional]
**category** | **string** | 语录分类。 | [optional]
**content** | **string** | 语录正文。 | [optional]
**content_length** | **int** | 正文字数。 | [optional]
**corpus** | **string** | 所属语料库标识。 | [optional]
**created_at** | **string** | 语料入库时间戳（秒），部分语料返回。 | [optional]
**matched_tags** | **string[]** | 命中的标签，部分模式返回。 | [optional]
**source** | **string** | 语录出处或来源。 | [optional]
**uuid** | **string** | 语录唯一标识。 | [optional]
**current_time** | **string** | 仅 moment 模式返回，服务器当前时间，ISO 8601 格式。 | [optional]
**date** | **string** | 仅 daily 模式返回，对应日期，格式 YYYY-MM-DD。 | [optional]
**item** | [**\OpenAPI\Client\Model\GetSayingRandom200ResponseOneOf1Item**](GetSayingRandom200ResponseOneOf1Item.md) |  | [optional]
**mode** | **string** | 当前运行模式。 | [optional]
**scene** | [**\OpenAPI\Client\Model\GetSayingRandom200ResponseOneOf1Scene**](GetSayingRandom200ResponseOneOf1Scene.md) |  | [optional]
**seed** | **string** | 当次结果的确定性种子。 | [optional]
**time_segment** | **string** | 仅 moment 模式返回，命中的时段标识。 | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
