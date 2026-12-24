# # ContentsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ids** | **string[]** |  |
**text** | **bool** |  | [optional] [default to true]
**snapshot_as_of** | **string** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. |
**summary** | **array<string,mixed>** | Request a summary with true or an object. Optional bounded JSON Schema for structured results. | [optional]
**highlights** | **array<string,mixed>** | Request excerpts with true or an object. Set semantic to use AI. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
