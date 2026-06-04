# Aurigma\ImageProcessingHub\VectorizeVendorsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**vectorizeVendorsAddVendor()**](VectorizeVendorsApi.md#vectorizeVendorsAddVendor) | **POST** /api/image-processing-hub/v1/vectorize/vendors | Adds a new image vectorization vendor. |
| [**vectorizeVendorsDeleteVendor()**](VectorizeVendorsApi.md#vectorizeVendorsDeleteVendor) | **DELETE** /api/image-processing-hub/v1/vectorize/vendors/{id} | Deletes an image vectorization vendor by ID. |
| [**vectorizeVendorsGetAllVendors()**](VectorizeVendorsApi.md#vectorizeVendorsGetAllVendors) | **GET** /api/image-processing-hub/v1/vectorize/vendors | Returns a list of all image vectorization vendors. |
| [**vectorizeVendorsUpdateVendor()**](VectorizeVendorsApi.md#vectorizeVendorsUpdateVendor) | **PUT** /api/image-processing-hub/v1/vectorize/vendors/{id} | Updates an image vectorization vendor by ID. |


## `vectorizeVendorsAddVendor()`

```php
vectorizeVendorsAddVendor($tenant_id, $vectorize_vendor_creation_model): \Aurigma\ImageProcessingHub\Model\VectorizeVendorDto
```

Adds a new image vectorization vendor.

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


$apiInstance = new Aurigma\ImageProcessingHub\Api\VectorizeVendorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tenant_id = 56; // int | Tenant ID.
$vectorize_vendor_creation_model = new \Aurigma\ImageProcessingHub\Model\VectorizeVendorCreationModel(); // \Aurigma\ImageProcessingHub\Model\VectorizeVendorCreationModel | The model to add an image vectorization vendor.

try {
    $result = $apiInstance->vectorizeVendorsAddVendor($tenant_id, $vectorize_vendor_creation_model);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling VectorizeVendorsApi->vectorizeVendorsAddVendor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tenant_id** | **int**| Tenant ID. | [optional] |
| **vectorize_vendor_creation_model** | [**\Aurigma\ImageProcessingHub\Model\VectorizeVendorCreationModel**](../Model/VectorizeVendorCreationModel.md)| The model to add an image vectorization vendor. | [optional] |

### Return type

[**\Aurigma\ImageProcessingHub\Model\VectorizeVendorDto**](../Model/VectorizeVendorDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json-patch+json`, `application/json`, `text/json`, `application/*+json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `vectorizeVendorsDeleteVendor()`

```php
vectorizeVendorsDeleteVendor($id, $tenant_id): \Aurigma\ImageProcessingHub\Model\VectorizeVendorDto
```

Deletes an image vectorization vendor by ID.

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


$apiInstance = new Aurigma\ImageProcessingHub\Api\VectorizeVendorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID of the image vectorization vendor.
$tenant_id = 56; // int | Tenant ID.

try {
    $result = $apiInstance->vectorizeVendorsDeleteVendor($id, $tenant_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling VectorizeVendorsApi->vectorizeVendorsDeleteVendor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID of the image vectorization vendor. | |
| **tenant_id** | **int**| Tenant ID. | [optional] |

### Return type

[**\Aurigma\ImageProcessingHub\Model\VectorizeVendorDto**](../Model/VectorizeVendorDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `vectorizeVendorsGetAllVendors()`

```php
vectorizeVendorsGetAllVendors($tenant_id): \Aurigma\ImageProcessingHub\Model\VectorizeVendorDto[]
```

Returns a list of all image vectorization vendors.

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


$apiInstance = new Aurigma\ImageProcessingHub\Api\VectorizeVendorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tenant_id = 56; // int | Tenant ID.

try {
    $result = $apiInstance->vectorizeVendorsGetAllVendors($tenant_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling VectorizeVendorsApi->vectorizeVendorsGetAllVendors: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tenant_id** | **int**| Tenant ID. | [optional] |

### Return type

[**\Aurigma\ImageProcessingHub\Model\VectorizeVendorDto[]**](../Model/VectorizeVendorDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `vectorizeVendorsUpdateVendor()`

```php
vectorizeVendorsUpdateVendor($id, $vectorize_vendor_update_model, $tenant_id): \Aurigma\ImageProcessingHub\Model\VectorizeVendorDto
```

Updates an image vectorization vendor by ID.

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


$apiInstance = new Aurigma\ImageProcessingHub\Api\VectorizeVendorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID of the image vectorization vendor.
$vectorize_vendor_update_model = new \Aurigma\ImageProcessingHub\Model\VectorizeVendorUpdateModel(); // \Aurigma\ImageProcessingHub\Model\VectorizeVendorUpdateModel | The model to update an image vectorization vendor.
$tenant_id = 56; // int | Tenant ID.

try {
    $result = $apiInstance->vectorizeVendorsUpdateVendor($id, $vectorize_vendor_update_model, $tenant_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling VectorizeVendorsApi->vectorizeVendorsUpdateVendor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID of the image vectorization vendor. | |
| **vectorize_vendor_update_model** | [**\Aurigma\ImageProcessingHub\Model\VectorizeVendorUpdateModel**](../Model/VectorizeVendorUpdateModel.md)| The model to update an image vectorization vendor. | |
| **tenant_id** | **int**| Tenant ID. | [optional] |

### Return type

[**\Aurigma\ImageProcessingHub\Model\VectorizeVendorDto**](../Model/VectorizeVendorDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json-patch+json`, `application/json`, `text/json`, `application/*+json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
