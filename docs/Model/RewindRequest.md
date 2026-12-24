# # RewindRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |
**compare_as_of** | **string** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. | [optional]
**formats** | **string[]** |  | [optional]
**snapshot_as_of** | **string** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. | [optional]
**summary** | **array<string,mixed>** | Request a summary with true or an object. Optional bounded JSON Schema for structured results. | [optional]
**highlights** | **array<string,mixed>** | Request excerpts with true or an object. Set semantic to use AI. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
