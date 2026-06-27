# ListPosts200ResponseAnyOfDataPostsInnerTargetsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**String**> |  | 
**post_id** | Option<**String**> |  | 
**platform** | **Platform** |  (enum: twitter, pinterest, linkedin, bluesky, mastodon, reddit, telegram, youtube, facebook, instagram, threads, tiktok, googlebusiness) | 
**account_id** | Option<**String**> |  | [optional]
**status** | **Status** |  (enum: draft, scheduled, publishing, published, unpublished, failed, partial, cancelled) | 
**custom_content** | Option<**String**> |  | [optional]
**custom_media** | Option<[**Vec<models::ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner>**](ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner.md)> |  | [optional]
**scheduled_for** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**platform_specific_data** | Option<[**models::ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificData**](ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificData.md)> |  | [optional]
**platform_post_id** | Option<**String**> |  | [optional]
**native_url** | Option<**String**> |  | [optional]
**error** | Option<**String**> |  | [optional]
**created_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | 
**updated_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


