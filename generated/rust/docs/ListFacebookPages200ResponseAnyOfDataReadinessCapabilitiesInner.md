# ListFacebookPages200ResponseAnyOfDataReadinessCapabilitiesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **Key** |  (enum: publish, schedule, media_upload, video_upload, photo_upload, first_comment, playlist, page_selection, account_selection, creator_info, location_selection, location_management, reviews, analytics, verification, place_actions, lifecycle_edit, lifecycle_unpublish) | 
**supported** | **bool** |  | 
**status** | Option<**Status**> |  (enum: ready, needs_setup, needs_reconnect, blocked, unsupported, unknown) | [optional]
**reason** | Option<**String**> |  | [optional]
**required_scopes** | Option<**Vec<String>**> |  | [optional]
**required_permissions** | Option<**Vec<String>**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


