# Aurigma\ImageProcessingHub\VectorizeApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**vectorizeVectorize()**](VectorizeApi.md#vectorizeVectorize) | **POST** /api/image-processing-hub/v1/vectorize/to-resource | Vectorizes the image and saves it as a resource. |
| [**vectorizeVectorizeFromUrl()**](VectorizeApi.md#vectorizeVectorizeFromUrl) | **POST** /api/image-processing-hub/v1/vectorize/from-url/to-resource | Vectorizes the image from URL and saves it as a resource. |


## `vectorizeVectorize()`

```php
vectorizeVectorize($tenant_id, $vendor, $source_file, $resource_params_owner_id, $resource_params_namespace, $resource_params_name, $resource_params_source_id, $resource_params_type, $resource_params_anonymous_access, $resource_params_overwrite_existing): \Aurigma\ImageProcessingHub\Model\ProcessingResultDto
```

Vectorizes the image and saves it as a resource.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKey
$config = Aurigma\ImageProcessingHub\Configuration::getDefaultConfiguration()->setApiKey('X-API-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Aurigma\ImageProcessingHub\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-Key', 'Bearer');

// Configure OAuth2 access token for authorization: OAuth2ClientCredentials
$config = Aurigma\ImageProcessingHub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure OAuth2 access token for authorization: OAuth2Code
$config = Aurigma\ImageProcessingHub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure OAuth2 access token for authorization: OAuth2Implicit
$config = Aurigma\ImageProcessingHub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure API key authorization: Bearer
$config = Aurigma\ImageProcessingHub\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Aurigma\ImageProcessingHub\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');


$apiInstance = new Aurigma\ImageProcessingHub\Api\VectorizeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tenant_id = 56; // int | Tenant ID.
$vendor = new \Aurigma\ImageProcessingHub\Model\VectorizeVendorType(); // \Aurigma\ImageProcessingHub\Model\VectorizeVendorType | The type of vendor.  If the type is not specified, the default vendor is used.
$source_file = "/path/to/file.txt"; // \SplFileObject | Source file.
$resource_params_owner_id = 'resource_params_owner_id_example'; // string | Resource owner ID.
$resource_params_namespace = 'resource_params_namespace_example'; // string | Resource namespace.
$resource_params_name = 'resource_params_name_example'; // string | Resource name.
$resource_params_source_id = 'resource_params_source_id_example'; // string | ID of the source resource. Optional.
$resource_params_type = 'resource_params_type_example'; // string | Resource type.
$resource_params_anonymous_access = True; // bool | Indicates if a preview resource should be available for downloading for anonymous users.
$resource_params_overwrite_existing = True; // bool | Flag that indicates if an existing resource should be overwritten. Optional.

try {
    $result = $apiInstance->vectorizeVectorize($tenant_id, $vendor, $source_file, $resource_params_owner_id, $resource_params_namespace, $resource_params_name, $resource_params_source_id, $resource_params_type, $resource_params_anonymous_access, $resource_params_overwrite_existing);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling VectorizeApi->vectorizeVectorize: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tenant_id** | **int**| Tenant ID. | [optional] |
| **vendor** | [**\Aurigma\ImageProcessingHub\Model\VectorizeVendorType**](../Model/VectorizeVendorType.md)| The type of vendor.  If the type is not specified, the default vendor is used. | [optional] |
| **source_file** | **\SplFileObject****\SplFileObject**| Source file. | [optional] |
| **resource_params_owner_id** | **string**| Resource owner ID. | [optional] |
| **resource_params_namespace** | **string**| Resource namespace. | [optional] |
| **resource_params_name** | **string**| Resource name. | [optional] |
| **resource_params_source_id** | **string**| ID of the source resource. Optional. | [optional] |
| **resource_params_type** | **string**| Resource type. | [optional] |
| **resource_params_anonymous_access** | **bool**| Indicates if a preview resource should be available for downloading for anonymous users. | [optional] |
| **resource_params_overwrite_existing** | **bool**| Flag that indicates if an existing resource should be overwritten. Optional. | [optional] |

### Return type

[**\Aurigma\ImageProcessingHub\Model\ProcessingResultDto**](../Model/ProcessingResultDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `vectorizeVectorizeFromUrl()`

```php
vectorizeVectorizeFromUrl($tenant_id, $vectorize_from_url_model): \Aurigma\ImageProcessingHub\Model\ProcessingResultDto
```

Vectorizes the image from URL and saves it as a resource.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: ApiKey
$config = Aurigma\ImageProcessingHub\Configuration::getDefaultConfiguration()->setApiKey('X-API-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Aurigma\ImageProcessingHub\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-Key', 'Bearer');

// Configure OAuth2 access token for authorization: OAuth2ClientCredentials
$config = Aurigma\ImageProcessingHub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure OAuth2 access token for authorization: OAuth2Code
$config = Aurigma\ImageProcessingHub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure OAuth2 access token for authorization: OAuth2Implicit
$config = Aurigma\ImageProcessingHub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure API key authorization: Bearer
$config = Aurigma\ImageProcessingHub\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Aurigma\ImageProcessingHub\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');


$apiInstance = new Aurigma\ImageProcessingHub\Api\VectorizeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tenant_id = 56; // int | Tenant ID.
$vectorize_from_url_model = new \Aurigma\ImageProcessingHub\Model\VectorizeFromUrlModel(); // \Aurigma\ImageProcessingHub\Model\VectorizeFromUrlModel

try {
    $result = $apiInstance->vectorizeVectorizeFromUrl($tenant_id, $vectorize_from_url_model);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling VectorizeApi->vectorizeVectorizeFromUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tenant_id** | **int**| Tenant ID. | [optional] |
| **vectorize_from_url_model** | [**\Aurigma\ImageProcessingHub\Model\VectorizeFromUrlModel**](../Model/VectorizeFromUrlModel.md)|  | [optional] |

### Return type

[**\Aurigma\ImageProcessingHub\Model\ProcessingResultDto**](../Model/ProcessingResultDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json-patch+json`, `application/json`, `text/json`, `application/*+json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
