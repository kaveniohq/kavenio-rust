# ListFacebookPages200ResponseAnyOfDataReadiness

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **Platform** |  (enum: twitter, facebook, instagram, linkedin, tiktok, youtube, threads, reddit, pinterest, bluesky, mastodon, googlebusiness, telegram, snapchat, discord, whatsapp, metaads, googleads, tiktokads, linkedinads, pinterestads, xads) | 
**ready** | **bool** |  | 
**status** | **Status** |  (enum: ready, needs_setup, needs_reconnect, blocked, unsupported, unknown) | 
**checked_at** | Option<**String**> |  | [optional]
**reconnect_recommended** | Option<**bool**> |  | [optional]
**selected_destination_id** | Option<**String**> |  | [optional]
**selected_destination_name** | Option<**String**> |  | [optional]
**missing_scopes** | Option<**Vec<String>**> |  | [optional]
**missing_permissions** | Option<**Vec<String>**> |  | [optional]
**missing_destinations** | Option<**Vec<String>**> |  | [optional]
**issues** | Option<[**Vec<models::ListFacebookPages200ResponseAnyOfDataReadinessIssuesInner>**](ListFacebookPages200ResponseAnyOfDataReadinessIssuesInner.md)> |  | [optional]
**capabilities** | Option<[**Vec<models::ListFacebookPages200ResponseAnyOfDataReadinessCapabilitiesInner>**](ListFacebookPages200ResponseAnyOfDataReadinessCapabilitiesInner.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


