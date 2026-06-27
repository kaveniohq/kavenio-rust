# ListPosts200ResponseAnyOfDataPostsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**String**> |  | 
**organization_id** | **String** |  | 
**profile_id** | Option<**String**> |  | [optional]
**created_by** | **String** |  | 
**title** | Option<**String**> |  | [optional]
**content** | Option<**String**> |  | [optional]
**status** | **Status** |  (enum: draft, scheduled, publishing, published, unpublished, failed, partial, cancelled) | 
**scheduled_for** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**published_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**timezone** | Option<**String**> |  | [optional]
**media_items** | [**Vec<models::ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner>**](ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner.md) |  | 
**tags** | **Vec<String>** |  | 
**hashtags** | **Vec<String>** |  | 
**mentions** | **Vec<String>** |  | 
**metadata** | **std::collections::HashMap<String, serde_json::Value>** |  | 
**crossposting_enabled** | **bool** |  | 
**queued_from_profile** | Option<**String**> |  | [optional]
**queue_id** | Option<**String**> |  | [optional]
**recycling** | Option<[**models::ListPosts200ResponseAnyOfDataPostsInnerRecycling**](ListPosts200ResponseAnyOfDataPostsInnerRecycling.md)> |  | [optional]
**targets** | [**Vec<models::ListPosts200ResponseAnyOfDataPostsInnerTargetsInner>**](ListPosts200ResponseAnyOfDataPostsInnerTargetsInner.md) |  | 
**created_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | 
**updated_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


