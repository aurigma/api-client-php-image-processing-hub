# Aurigma\ImageProcessingHub\GenerateByTextApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**generateByTextGenerateImageByText()**](GenerateByTextApi.md#generateByTextGenerateImageByText) | **POST** /api/image-processing-hub/v1/generate-by-text/to-resource | Generates an image based on a text description and saves it as a resource. |


## `generateByTextGenerateImageByText()`

```php
generateByTextGenerateImageByText($tenant_id, $generate_by_text_model): \Aurigma\ImageProcessingHub\Model\ProcessingResultDto
```

Generates an image based on a text description and saves it as a resource.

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


$apiInstance = new Aurigma\ImageProcessingHub\Api\GenerateByTextApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tenant_id = 56; // int | Tenant ID.
$generate_by_text_model = new \Aurigma\ImageProcessingHub\Model\GenerateByTextModel(); // \Aurigma\ImageProcessingHub\Model\GenerateByTextModel

try {
    $result = $apiInstance->generateByTextGenerateImageByText($tenant_id, $generate_by_text_model);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GenerateByTextApi->generateByTextGenerateImageByText: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tenant_id** | **int**| Tenant ID. | [optional] |
| **generate_by_text_model** | [**\Aurigma\ImageProcessingHub\Model\GenerateByTextModel**](../Model/GenerateByTextModel.md)|  | [optional] |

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
