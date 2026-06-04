# # RemoveBackgroundVendorDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Unique identifier (primary key). | [optional]
**type** | [**\Aurigma\ImageProcessingHub\Model\RemoveBackgroundVendorType**](RemoveBackgroundVendorType.md) | Vendor type. | [optional]
**use_test_mode** | **bool** | Indicates if test mode is enabled. | [optional]
**is_default_vendor** | **bool** | Indicates if the vendor is the default.  Only one vendor can be specified as the default vendor. | [optional]
**api_key** | **string** | API-key. | [optional]
**short_term_limit** | **int** | Maximum number of allowed operations within a short period (e.g., 10 minutes).  The default value is &#x60;0&#x60;, which means this limit is not applied. | [optional]
**hourly_limit** | **int** | Maximum number of allowed operations within one hour.  The default value is &#x60;0&#x60;, which means this limit is not applied. | [optional]
**daily_limit** | **int** | Maximum number of allowed operations within one day.   The default value is &#x60;0&#x60;, which means this limit is not applied. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
