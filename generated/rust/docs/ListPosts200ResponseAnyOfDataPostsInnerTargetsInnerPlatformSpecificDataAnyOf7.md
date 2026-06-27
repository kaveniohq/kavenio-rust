# ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf7

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page_id** | Option<**String**> |  | [optional]
**content_type** | Option<**ContentType**> |  (enum: feed, story, reel, video) | [optional]
**first_comment** | Option<**String**> |  | [optional]
**title** | Option<**String**> |  | [optional]
**reel_title** | Option<**String**> |  | [optional]
**link** | Option<**String**> |  | [optional]
**carousel_link** | Option<**String**> |  | [optional]
**carousel_cards** | Option<[**Vec<models::ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf7CarouselCardsInner>**](ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf7CarouselCardsInner.md)> |  | [optional]
**unpublished_content_type** | Option<**UnpublishedContentType**> |  (enum: draft, scheduled) | [optional]
**draft** | Option<**bool**> |  | [optional]
**scheduled_publish_time** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**geo_restriction** | Option<[**models::ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf7GeoRestriction**](ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf7GeoRestriction.md)> |  | [optional]
**geo_restrictions** | Option<[**models::ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf7GeoRestriction**](ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf7GeoRestriction.md)> |  | [optional]
**multi_page_targets** | Option<**Vec<String>**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


