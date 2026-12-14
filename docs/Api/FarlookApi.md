# Farlook\FarlookApi

All URIs are relative to https://farlook.invalid, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**batchExtract()**](FarlookApi.md#batchExtract) | **POST** /v1/batch-extract | Extract a list of public pages |
| [**cancelJob()**](FarlookApi.md#cancelJob) | **POST** /v1/jobs/{id}/cancel | Cancel a job |
| [**crawl()**](FarlookApi.md#crawl) | **POST** /v1/crawl | Read a bounded set of site pages |
| [**extract()**](FarlookApi.md#extract) | **POST** /v1/extract | Turn a page into readable content |
| [**job()**](FarlookApi.md#job) | **GET** /v1/jobs/{id} | Get a job and its result |
| [**jobs()**](FarlookApi.md#jobs) | **GET** /v1/jobs | List background jobs |
| [**logs()**](FarlookApi.md#logs) | **GET** /v1/logs | List request logs |
| [**map()**](FarlookApi.md#map) | **POST** /v1/map | Discover page and sitemap URLs |
| [**registerWebhook()**](FarlookApi.md#registerWebhook) | **POST** /v1/jobs/{id}/webhook | Register a completion webhook |
| [**research()**](FarlookApi.md#research) | **POST** /v1/research | Generate a source-linked report |
| [**search()**](FarlookApi.md#search) | **POST** /v1/search | Find pages across the web |
| [**usage()**](FarlookApi.md#usage) | **GET** /v1/usage | Read your workspace balance |
| [**webhookStatus()**](FarlookApi.md#webhookStatus) | **GET** /v1/jobs/{id}/webhook | Read webhook delivery status |


## `batchExtract()`

```php
batchExtract($batch_extract_request, $idempotency_key): \Farlook\Model\Map202Response
```

Extract a list of public pages

Creates a background job for up to 20 unique public URLs. Returns successful pages and individual failures; poll the job for results.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Farlook\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Farlook\Api\FarlookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$batch_extract_request = {"urls":["https://www.postgresql.org/about/"]}; // \Farlook\Model\BatchExtractRequest
$idempotency_key = 'idempotency_key_example'; // string | Use a unique key per logical operation and reuse it for retries with identical input.

try {
    $result = $apiInstance->batchExtract($batch_extract_request, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FarlookApi->batchExtract: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **batch_extract_request** | [**\Farlook\Model\BatchExtractRequest**](../Model/BatchExtractRequest.md)|  | |
| **idempotency_key** | **string**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**\Farlook\Model\Map202Response**](../Model/Map202Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `cancelJob()`

```php
cancelJob($id): \Farlook\Model\CancelJob200Response
```

Cancel a job

Cancels a pending or running job and refunds its reservation when the transition succeeds. An in-flight upstream call may finish, but its result is discarded. Terminal jobs cannot be cancelled.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Farlook\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Farlook\Api\FarlookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Job ID returned by map, crawl, batch extract or research.

try {
    $result = $apiInstance->cancelJob($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FarlookApi->cancelJob: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Job ID returned by map, crawl, batch extract or research. | |

### Return type

[**\Farlook\Model\CancelJob200Response**](../Model/CancelJob200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `crawl()`

```php
crawl($crawl_request, $idempotency_key): \Farlook\Model\Map202Response
```

Read a bounded set of site pages

Follows same-origin links, deduplicates URLs and keeps successful pages when others fail. max_pages limits attempted pages, not guaranteed successes. Stops starting pages after 120 seconds; an in-flight fetch can finish later. Cancellation is checked between pages.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Farlook\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Farlook\Api\FarlookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$crawl_request = {"url":"https://www.postgresql.org/","max_pages":3}; // \Farlook\Model\CrawlRequest
$idempotency_key = 'idempotency_key_example'; // string | Use a unique key per logical operation and reuse it for retries with identical input.

try {
    $result = $apiInstance->crawl($crawl_request, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FarlookApi->crawl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **crawl_request** | [**\Farlook\Model\CrawlRequest**](../Model/CrawlRequest.md)|  | |
| **idempotency_key** | **string**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**\Farlook\Model\Map202Response**](../Model/Map202Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `extract()`

```php
extract($extract_request, $idempotency_key): \Farlook\Model\Extract200Response
```

Turn a page into readable content

Fetches one public HTML page and extracts its main content. Optional schema requests structured JSON from the configured model. No JavaScript rendering, browser interactions, PDF/OCR or external-provider fallback.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Farlook\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Farlook\Api\FarlookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$extract_request = {"url":"https://www.postgresql.org/about/","formats":["markdown","text"]}; // \Farlook\Model\ExtractRequest
$idempotency_key = 'idempotency_key_example'; // string | Use a unique key per logical operation and reuse it for retries with identical input.

try {
    $result = $apiInstance->extract($extract_request, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FarlookApi->extract: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **extract_request** | [**\Farlook\Model\ExtractRequest**](../Model/ExtractRequest.md)|  | |
| **idempotency_key** | **string**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**\Farlook\Model\Extract200Response**](../Model/Extract200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `job()`

```php
job($id): \Farlook\Model\Map202Response
```

Get a job and its result

Poll this endpoint until status is succeeded, failed or cancelled. The result field appears after success.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Farlook\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Farlook\Api\FarlookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Job ID returned by map, crawl, batch extract or research.

try {
    $result = $apiInstance->job($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FarlookApi->job: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Job ID returned by map, crawl, batch extract or research. | |

### Return type

[**\Farlook\Model\Map202Response**](../Model/Map202Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `jobs()`

```php
jobs($limit, $cursor, $type, $status): \Farlook\Model\Jobs200Response
```

List background jobs

Lists jobs belonging to the API key’s workspace, newest first.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Farlook\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Farlook\Api\FarlookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 50; // int | Page size.
$cursor = 'cursor_example'; // string | Use next_cursor from the previous response. Newest records first.
$type = 'type_example'; // string | Filter by operation.
$status = 'status_example'; // string | Filter by job status.

try {
    $result = $apiInstance->jobs($limit, $cursor, $type, $status);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FarlookApi->jobs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| Page size. | [optional] [default to 50] |
| **cursor** | **string**| Use next_cursor from the previous response. Newest records first. | [optional] |
| **type** | **string**| Filter by operation. | [optional] |
| **status** | **string**| Filter by job status. | [optional] |

### Return type

[**\Farlook\Model\Jobs200Response**](../Model/Jobs200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `logs()`

```php
logs($limit, $cursor, $operation, $status_code): \Farlook\Model\Logs200Response
```

List request logs

Returns workspace request records, newest first. Paginate using next_cursor.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Farlook\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Farlook\Api\FarlookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 50; // int | Page size.
$cursor = 'cursor_example'; // string | Use next_cursor from the previous response. Newest records first.
$operation = 'operation_example'; // string | Filter by billed operation.
$status_code = 56; // int | Filter by HTTP status.

try {
    $result = $apiInstance->logs($limit, $cursor, $operation, $status_code);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FarlookApi->logs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| Page size. | [optional] [default to 50] |
| **cursor** | **string**| Use next_cursor from the previous response. Newest records first. | [optional] |
| **operation** | **string**| Filter by billed operation. | [optional] |
| **status_code** | **int**| Filter by HTTP status. | [optional] |

### Return type

[**\Farlook\Model\Logs200Response**](../Model/Logs200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `map()`

```php
map($map_request, $idempotency_key): \Farlook\Model\Map202Response
```

Discover page and sitemap URLs

Discovers page links and same-origin sitemap URLs, including robots.txt directives and nested sitemaps. Accepts a page or sitemap URL. Returns at most 500 URLs; processes at most 5 sitemap documents and 8 total fetches within 45 seconds. Page links can include external URLs; sitemap fetches stay on the exact origin. Results are bounded, not a guaranteed complete site inventory.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Farlook\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Farlook\Api\FarlookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$map_request = {"url":"https://www.postgresql.org/"}; // \Farlook\Model\MapRequest
$idempotency_key = 'idempotency_key_example'; // string | Use a unique key per logical operation and reuse it for retries with identical input.

try {
    $result = $apiInstance->map($map_request, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FarlookApi->map: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **map_request** | [**\Farlook\Model\MapRequest**](../Model/MapRequest.md)|  | |
| **idempotency_key** | **string**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**\Farlook\Model\Map202Response**](../Model/Map202Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `registerWebhook()`

```php
registerWebhook($id, $register_webhook_request, $idempotency_key): \Farlook\Model\WebhookStatus200Response
```

Register a completion webhook

Register one public HTTPS callback per job. A terminal job is delivered with a signed status notification, with up to five attempts.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Farlook\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Farlook\Api\FarlookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Job ID returned by map, crawl, batch extract or research.
$register_webhook_request = {"url":"https://example.com/farlook-webhook","secret":"replace-with-your-own-random-signing-secret"}; // \Farlook\Model\RegisterWebhookRequest
$idempotency_key = 'idempotency_key_example'; // string | Use a unique key per logical operation and reuse it for retries with identical input.

try {
    $result = $apiInstance->registerWebhook($id, $register_webhook_request, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FarlookApi->registerWebhook: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Job ID returned by map, crawl, batch extract or research. | |
| **register_webhook_request** | [**\Farlook\Model\RegisterWebhookRequest**](../Model/RegisterWebhookRequest.md)|  | |
| **idempotency_key** | **string**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**\Farlook\Model\WebhookStatus200Response**](../Model/WebhookStatus200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `research()`

```php
research($research_request, $idempotency_key): \Farlook\Model\Map202Response
```

Generate a source-linked report

Searches for up to 10 source URLs for mini or 20 for pro, then extracts their main text before report generation. The maximum is reserved upfront; unused credits are returned after settlement. Up to four extractions run concurrently within a 120-second source budget. Failed sources are excluded and listed in source_errors; if none succeed, the job fails and its reservation is refunded. The model receives at most 6,000 characters per successful page. evidence_type is extracted_pages. Citation identifiers are checked; this is not independent fact verification or iterative research.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Farlook\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Farlook\Api\FarlookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$research_request = {"query":"Compare PostgreSQL indexing strategies","mode":"mini"}; // \Farlook\Model\ResearchRequest
$idempotency_key = 'idempotency_key_example'; // string | Use a unique key per logical operation and reuse it for retries with identical input.

try {
    $result = $apiInstance->research($research_request, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FarlookApi->research: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **research_request** | [**\Farlook\Model\ResearchRequest**](../Model/ResearchRequest.md)|  | |
| **idempotency_key** | **string**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**\Farlook\Model\Map202Response**](../Model/Map202Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `search()`

```php
search($search_request, $idempotency_key): \Farlook\Model\Search200Response
```

Find pages across the web

Returns ranked search results and formatted search excerpts. Basic and advanced use the same backend. Requested results are billed in blocks of ten.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Farlook\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Farlook\Api\FarlookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$search_request = {"query":"PostgreSQL documentation","max_results":5}; // \Farlook\Model\SearchRequest
$idempotency_key = 'idempotency_key_example'; // string | Use a unique key per logical operation and reuse it for retries with identical input.

try {
    $result = $apiInstance->search($search_request, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FarlookApi->search: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **search_request** | [**\Farlook\Model\SearchRequest**](../Model/SearchRequest.md)|  | |
| **idempotency_key** | **string**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**\Farlook\Model\Search200Response**](../Model/Search200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `usage()`

```php
usage(): \Farlook\Model\Usage200Response
```

Read your workspace balance

Returns the current credit balance, plan and USD balance in integer cents. The workspace is determined by the API key.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Farlook\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Farlook\Api\FarlookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->usage();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FarlookApi->usage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Farlook\Model\Usage200Response**](../Model/Usage200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `webhookStatus()`

```php
webhookStatus($id): \Farlook\Model\WebhookStatus200Response
```

Read webhook delivery status

Read attempts and delivery status for a job in your workspace.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Farlook\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Farlook\Api\FarlookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Job ID returned by map, crawl, batch extract or research.

try {
    $result = $apiInstance->webhookStatus($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FarlookApi->webhookStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Job ID returned by map, crawl, batch extract or research. | |

### Return type

[**\Farlook\Model\WebhookStatus200Response**](../Model/WebhookStatus200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
