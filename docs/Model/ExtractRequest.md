# # ExtractRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |
**formats** | **string[]** | Representations returned under content. HTML is sanitized main-content HTML, not the original page. | [optional]
**include_raw_html** | **bool** | Also return the fetched, untrusted original HTML under raw_html. Never render it directly. | [optional] [default to false]
**schema** | **object** | Optional bounded JSON Schema (object, arrays and primitive types; no external references). | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
