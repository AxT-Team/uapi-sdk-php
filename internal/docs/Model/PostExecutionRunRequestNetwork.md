# # PostExecutionRunRequestNetwork

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_hosts** | **string[]** | public 模式下允许访问的主机列表（限纯域名或IP）。最多 16 项。 | [optional]
**allow_ports** | **int[]** | public 模式下允许访问的目标端口。未提供时默认为 80 和 443。 | [optional]
**mode** | **string** | offline: 完全断网；public: 受控公网访问；internal: 自由访问网络。 | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
