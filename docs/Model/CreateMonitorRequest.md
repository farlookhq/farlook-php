# # CreateMonitorRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |
**interval_seconds** | **int** |  | [optional] [default to 3600]
**max_pages** | **int** | Include the starting URL. Set above 1 to discover same-origin links. | [optional] [default to 1]
**alerts** | [**\Farlook\Model\CreateMonitorRequestAlerts**](CreateMonitorRequestAlerts.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
