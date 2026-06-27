# \MediaApi

All URIs are relative to *https://api.kavenio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_media_presign**](MediaApi.md#create_media_presign) | **POST** /v1/media/presign | Create a media presign URL
[**upload_media_batch**](MediaApi.md#upload_media_batch) | **POST** /v1/media/upload | Upload media
[**validate_media**](MediaApi.md#validate_media) | **POST** /v1/tools/validate/media | Validate media



## create_media_presign

> models::CreateMediaPresign200Response create_media_presign(create_media_presign_request)
Create a media presign URL

Creates a short-lived upload URL and public media URL for direct upload workflows.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_media_presign_request** | [**CreateMediaPresignRequest**](CreateMediaPresignRequest.md) |  | [required] |

### Return type

[**models::CreateMediaPresign200Response**](createMediaPresign_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## upload_media_batch

> models::UploadMediaBatch200Response upload_media_batch(upload_media_batch_request)
Upload media

Uploads one or more base64-encoded media items and returns public URLs.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**upload_media_batch_request** | [**UploadMediaBatchRequest**](UploadMediaBatchRequest.md) |  | [required] |

### Return type

[**models::UploadMediaBatch200Response**](uploadMediaBatch_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## validate_media

> models::ValidateMedia200Response validate_media(validate_media_request)
Validate media

Validates a public media URL and returns content type, size, type, and platform limit information when available.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**validate_media_request** | [**ValidateMediaRequest**](ValidateMediaRequest.md) |  | [required] |

### Return type

[**models::ValidateMedia200Response**](validateMedia_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

