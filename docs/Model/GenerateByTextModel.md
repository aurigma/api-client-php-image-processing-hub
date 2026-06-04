# # GenerateByTextModel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**vendor** | [**\Aurigma\ImageProcessingHub\Model\GenerateByTextVendorType**](GenerateByTextVendorType.md) | The type of vendor.  If the type is not specified, the default vendor is used. | [optional]
**prompt** | **string** | Text description of the image. |
**aspect_ratio** | [**\Aurigma\ImageProcessingHub\Model\AspectRatioType**](AspectRatioType.md) | Aspect ratio.&lt;br /&gt;  Supported values: \&quot;1:1\&quot;, \&quot;2:3\&quot;, \&quot;3:2\&quot;, \&quot;4:5\&quot;, \&quot;5:4\&quot;, \&quot;9:16\&quot;, \&quot;16:9\&quot;, \&quot;9:21\&quot;, \&quot;21:9\&quot;.&lt;br /&gt;  Default value: \&quot;1:1\&quot;. The \&quot;1:1\&quot; ratio corresponds to an image measuring 1024 x 1024 pixels. | [optional]
**resource_params** | [**\Aurigma\ImageProcessingHub\Model\GenerateByTextModelResourceParams**](GenerateByTextModelResourceParams.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
