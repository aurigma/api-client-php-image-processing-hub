# Aurigma\ImageProcessingHub\RemoveBackgroundVendorsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**removeBackgroundVendorsAddVendor()**](RemoveBackgroundVendorsApi.md#removeBackgroundVendorsAddVendor) | **POST** /api/image-processing-hub/v1/remove-background/vendors | Adds a new vendor of image background removal. |
| [**removeBackgroundVendorsDeleteVendor()**](RemoveBackgroundVendorsApi.md#removeBackgroundVendorsDeleteVendor) | **DELETE** /api/image-processing-hub/v1/remove-background/vendors/{id} | Deletes an vendor of image background removal by ID. |
| [**removeBackgroundVendorsGetAllVendors()**](RemoveBackgroundVendorsApi.md#removeBackgroundVendorsGetAllVendors) | **GET** /api/image-processing-hub/v1/remove-background/vendors | Returns all vendors of image background removal. |
| [**removeBackgroundVendorsUpdateVendor()**](RemoveBackgroundVendorsApi.md#removeBackgroundVendorsUpdateVendor) | **PUT** /api/image-processing-hub/v1/remove-background/vendors/{id} | Updates an vendor of image background removal by ID. |


## `removeBackgroundVendorsAddVendor()`

```php
removeBackgroundVendorsAddVendor($tenant_id, $remove_background_vendor_creation_model): \Aurigma\ImageProcessingHub\Model\RemoveBackgroundVendorDto
```

Adds a new vendor of image background removal.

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


$apiInstance = new Aurigma\ImageProcessingHub\Api\RemoveBackgroundVendorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tenant_id = 56; // int | Tenant ID.
$remove_background_vendor_creation_model = new \Aurigma\ImageProcessingHub\Model\RemoveBackgroundVendorCreationModel(); // \Aurigma\ImageProcessingHub\Model\RemoveBackgroundVendorCreationModel | The model to add an vendor of image background removal.

try {
    $result = $apiInstance->removeBackgroundVendorsAddVendor($tenant_id, $remove_background_vendor_creation_model);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RemoveBackgroundVendorsApi->removeBackgroundVendorsAddVendor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tenant_id** | **int**| Tenant ID. | [optional] |
| **remove_background_vendor_creation_model** | [**\Aurigma\ImageProcessingHub\Model\RemoveBackgroundVendorCreationModel**](../Model/RemoveBackgroundVendorCreationModel.md)| The model to add an vendor of image background removal. | [optional] |

### Return type

[**\Aurigma\ImageProcessingHub\Model\RemoveBackgroundVendorDto**](../Model/RemoveBackgroundVendorDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json-patch+json`, `application/json`, `text/json`, `application/*+json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `removeBackgroundVendorsDeleteVendor()`

```php
removeBackgroundVendorsDeleteVendor($id, $tenant_id): \Aurigma\ImageProcessingHub\Model\RemoveBackgroundVendorDto
```

Deletes an vendor of image background removal by ID.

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


$apiInstance = new Aurigma\ImageProcessingHub\Api\RemoveBackgroundVendorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID of the vendor of image background removal.
$tenant_id = 56; // int | Tenant ID.

try {
    $result = $apiInstance->removeBackgroundVendorsDeleteVendor($id, $tenant_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RemoveBackgroundVendorsApi->removeBackgroundVendorsDeleteVendor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID of the vendor of image background removal. | |
| **tenant_id** | **int**| Tenant ID. | [optional] |

### Return type

[**\Aurigma\ImageProcessingHub\Model\RemoveBackgroundVendorDto**](../Model/RemoveBackgroundVendorDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `removeBackgroundVendorsGetAllVendors()`

```php
removeBackgroundVendorsGetAllVendors($tenant_id): \Aurigma\ImageProcessingHub\Model\RemoveBackgroundVendorDto[]
```

Returns all vendors of image background removal.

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


$apiInstance = new Aurigma\ImageProcessingHub\Api\RemoveBackgroundVendorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tenant_id = 56; // int | Tenant ID.

try {
    $result = $apiInstance->removeBackgroundVendorsGetAllVendors($tenant_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RemoveBackgroundVendorsApi->removeBackgroundVendorsGetAllVendors: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tenant_id** | **int**| Tenant ID. | [optional] |

### Return type

[**\Aurigma\ImageProcessingHub\Model\RemoveBackgroundVendorDto[]**](../Model/RemoveBackgroundVendorDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `removeBackgroundVendorsUpdateVendor()`

```php
removeBackgroundVendorsUpdateVendor($id, $remove_background_vendor_update_model, $tenant_id): \Aurigma\ImageProcessingHub\Model\RemoveBackgroundVendorDto
```

Updates an vendor of image background removal by ID.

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


$apiInstance = new Aurigma\ImageProcessingHub\Api\RemoveBackgroundVendorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID of the vendor of image background removal.
$remove_background_vendor_update_model = new \Aurigma\ImageProcessingHub\Model\RemoveBackgroundVendorUpdateModel(); // \Aurigma\ImageProcessingHub\Model\RemoveBackgroundVendorUpdateModel | The model to update an vendor of image background removal.
$tenant_id = 56; // int | Tenant ID.

try {
    $result = $apiInstance->removeBackgroundVendorsUpdateVendor($id, $remove_background_vendor_update_model, $tenant_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RemoveBackgroundVendorsApi->removeBackgroundVendorsUpdateVendor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID of the vendor of image background removal. | |
| **remove_background_vendor_update_model** | [**\Aurigma\ImageProcessingHub\Model\RemoveBackgroundVendorUpdateModel**](../Model/RemoveBackgroundVendorUpdateModel.md)| The model to update an vendor of image background removal. | |
| **tenant_id** | **int**| Tenant ID. | [optional] |

### Return type

[**\Aurigma\ImageProcessingHub\Model\RemoveBackgroundVendorDto**](../Model/RemoveBackgroundVendorDto.md)

### Authorization

[ApiKey](../../README.md#ApiKey), [OAuth2ClientCredentials](../../README.md#OAuth2ClientCredentials), [OAuth2Code](../../README.md#OAuth2Code), [OAuth2Implicit](../../README.md#OAuth2Implicit), [Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json-patch+json`, `application/json`, `text/json`, `application/*+json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
