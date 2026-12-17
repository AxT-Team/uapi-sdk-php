# # GetMiscWeather200ResponseMinutelyPrecip

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**\OpenAPI\Client\Model\GetMiscWeather200ResponseMinutelyPrecipDataInner[]**](GetMiscWeather200ResponseMinutelyPrecipDataInner.md) | 分钟级降水数据点，相邻点间隔见 granularity_minutes | [optional]
**granularity_minutes** | **float** | 相邻数据点的时间间隔（分钟）。国内城市为1-2分钟，国际城市通常为15分钟，部分欧洲城市为5分钟 | [optional]
**summary** | **string** | 降水描述 | [optional]
**update_time** | **string** | 更新时间 | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
