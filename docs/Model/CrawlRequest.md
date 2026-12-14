# # CrawlRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |
**max_pages** | **int** |  | [optional] [default to 10]
**formats** | **string[]** | Representations returned under content. HTML is sanitized main-content HTML, not the original page. | [optional]
**include_raw_html** | **bool** | Also return the fetched, untrusted original HTML under raw_html. Never render it directly. | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
