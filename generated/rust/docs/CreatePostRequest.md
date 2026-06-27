# CreatePostRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**profile_id** | Option<**String**> |  | [optional]
**title** | Option<**String**> |  | [optional]
**content** | Option<**String**> |  | [optional]
**media_items** | Option<[**Vec<models::CreatePostRequestMediaItemsInner>**](CreatePostRequestMediaItemsInner.md)> |  | [optional]
**platforms** | Option<[**Vec<models::CreatePostRequestPlatformsInner>**](CreatePostRequestPlatformsInner.md)> |  | [optional]
**scheduled_for** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**publish_now** | Option<**bool**> |  | [optional]
**is_draft** | Option<**bool**> |  | [optional]
**timezone** | Option<**String**> |  | [optional]
**tags** | Option<**Vec<String>**> |  | [optional]
**hashtags** | Option<**Vec<String>**> |  | [optional]
**mentions** | Option<**Vec<String>**> |  | [optional]
**crossposting_enabled** | Option<**bool**> |  | [optional]
**facebook_settings** | Option<[**models::ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf7**](ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf7.md)> |  | [optional]
**tiktok_settings** | Option<[**models::ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf10**](ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf10.md)> |  | [optional]
**metadata** | Option<**std::collections::HashMap<String, serde_json::Value>**> |  | [optional]
**recycling** | Option<[**models::CreatePostRequestRecycling**](CreatePostRequestRecycling.md)> |  | [optional]
**queued_from_profile** | Option<**String**> |  | [optional]
**queue_id** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


