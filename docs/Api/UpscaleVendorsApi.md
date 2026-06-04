# Aurigma\ImageProcessingHub\UpscaleVendorsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**upscaleVendorsAddVendor()**](UpscaleVendorsApi.md#upscaleVendorsAddVendor) | **POST** /api/image-processing-hub/v1/upscale/vendors | Adds a new upscale vendor. |
| [**upscaleVendorsDeleteVendor()**](UpscaleVendorsApi.md#upscaleVendorsDeleteVendor) | **DELETE** /api/image-processing-hub/v1/upscale/vendors/{id} | Deletes an upscale vendor by ID. |
| [**upscaleVendorsGetAllVendors()**](UpscaleVendorsApi.md#upscaleVendorsGetAllVendors) | **GET** /api/image-processing-hub/v1/upscale/vendors | Returns all upscale vendors. |
| [**upscaleVendorsUpdateVendor()**](UpscaleVendorsApi.md#upscaleVendorsUpdateVendor) | **PUT** /api/image-processing-hub/v1/upscale/vendors/{id} | Updates an upscale vendor by ID. |


## `upscaleVendorsAddVendor()`

```php
upscaleVendorsAddVendor($tenant_id, $upscale_vendor_creation_model): \Aurigma\ImageProcessingHub\Model\UpscaleVendorDto
```

Adds a new upscale vendor.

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


$apiInstance = new Aurigma\ImageProcessingHub\Api\UpscaleVendorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tenant_id = 56; // int | Tenant ID.
$upscale_vendor_creation_model = new \Aurigma\ImageProcessingHub\Model\UpscaleVendorCreationModel(); // \Aurigma\ImageProcessingHub\Model\UpscaleVendorCreationModel | The model to add an upscale vendor.

try {
    $result = $apiInstance->upscaleVendorsAddVendor($tenant_id, $upscale_vendor_creation_model);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling UpscaleVendorsApi->upscaleVendorsAddVendor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tenant_id** | **int**| Tenant ID. | [optional] |
| **upscale_vendor_creation_model** | [**\Aurigma\ImageProcessingHub\Model\UpscaleVendorCreationModel**](../Model/UpscaleVendorCreationModel.md)| The model to add an upscale vendor. | [optional] |

### Return type

[**\Aurigma\ImageProcessingHub\Model\UpscaleVendorDto**](../Model/UpscaleVendorDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json-patch+json`, `application/json`, `text/json`, `application/*+json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `upscaleVendorsDeleteVendor()`

```php
upscaleVendorsDeleteVendor($id, $tenant_id): \Aurigma\ImageProcessingHub\Model\UpscaleVendorDto
```

Deletes an upscale vendor by ID.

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


$apiInstance = new Aurigma\ImageProcessingHub\Api\UpscaleVendorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID of the upscale vendor.
$tenant_id = 56; // int | Tenant ID.

try {
    $result = $apiInstance->upscaleVendorsDeleteVendor($id, $tenant_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling UpscaleVendorsApi->upscaleVendorsDeleteVendor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID of the upscale vendor. | |
| **tenant_id** | **int**| Tenant ID. | [optional] |

### Return type

[**\Aurigma\ImageProcessingHub\Model\UpscaleVendorDto**](../Model/UpscaleVendorDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `upscaleVendorsGetAllVendors()`

```php
upscaleVendorsGetAllVendors($tenant_id): \Aurigma\ImageProcessingHub\Model\UpscaleVendorDto[]
```

Returns all upscale vendors.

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


$apiInstance = new Aurigma\ImageProcessingHub\Api\UpscaleVendorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tenant_id = 56; // int | Tenant ID.

try {
    $result = $apiInstance->upscaleVendorsGetAllVendors($tenant_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling UpscaleVendorsApi->upscaleVendorsGetAllVendors: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tenant_id** | **int**| Tenant ID. | [optional] |

### Return type

[**\Aurigma\ImageProcessingHub\Model\UpscaleVendorDto[]**](../Model/UpscaleVendorDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `upscaleVendorsUpdateVendor()`

```php
upscaleVendorsUpdateVendor($id, $upscale_vendor_update_model, $tenant_id): \Aurigma\ImageProcessingHub\Model\UpscaleVendorDto
```

Updates an upscale vendor by ID.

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


$apiInstance = new Aurigma\ImageProcessingHub\Api\UpscaleVendorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID of the upscale vendor.
$upscale_vendor_update_model = new \Aurigma\ImageProcessingHub\Model\UpscaleVendorUpdateModel(); // \Aurigma\ImageProcessingHub\Model\UpscaleVendorUpdateModel | The model to update an upscale vendor.
$tenant_id = 56; // int | Tenant ID.

try {
    $result = $apiInstance->upscaleVendorsUpdateVendor($id, $upscale_vendor_update_model, $tenant_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling UpscaleVendorsApi->upscaleVendorsUpdateVendor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID of the upscale vendor. | |
| **upscale_vendor_update_model** | [**\Aurigma\ImageProcessingHub\Model\UpscaleVendorUpdateModel**](../Model/UpscaleVendorUpdateModel.md)| The model to update an upscale vendor. | |
| **tenant_id** | **int**| Tenant ID. | [optional] |

### Return type

[**\Aurigma\ImageProcessingHub\Model\UpscaleVendorDto**](../Model/UpscaleVendorDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json-patch+json`, `application/json`, `text/json`, `application/*+json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
