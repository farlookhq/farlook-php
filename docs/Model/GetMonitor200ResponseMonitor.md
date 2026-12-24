# # GetMonitor200ResponseMonitor

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  |
**url** | **string** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |
**interval_seconds** | **int** |  | [default to 3600]
**max_pages** | **int** | Include the starting URL. Set above 1 to discover same-origin links. | [default to 1]
**channels** | **string[]** |  |
**status** | **string** |  |
**checked_at** | **string** |  |
**next_check_at** | **string** |  |
**failures** | **int** |  |
**last_change** | **object** |  |
**pages** | [**\Farlook\Model\GetMonitor200ResponseMonitorPagesInner[]**](GetMonitor200ResponseMonitorPagesInner.md) | Included for site monitors. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
