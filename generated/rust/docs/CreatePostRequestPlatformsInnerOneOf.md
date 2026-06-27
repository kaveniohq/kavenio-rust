# CreatePostRequestPlatformsInnerOneOf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_id** | Option<**String**> |  | [optional]
**custom_content** | Option<**String**> |  | [optional]
**custom_media** | Option<[**Vec<models::CreatePostRequestMediaItemsInner>**](CreatePostRequestMediaItemsInner.md)> |  | [optional]
**scheduled_for** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**platform** | **Platform** |  (enum: twitter) | 
**platform_specific_data** | Option<[**models::CreatePostRequestPlatformsInnerOneOfPlatformSpecificData**](CreatePostRequestPlatformsInnerOneOfPlatformSpecificData.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


