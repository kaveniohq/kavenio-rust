# ListConnectProviders200ResponseAnyOfDataProvidersInnerEffectiveCredential

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **Source** |  (enum: system, organization, none) | 
**status** | **Status** |  (enum: missing, not_required, untested, verified, invalid, disabled, needs_oauth_test, test_failed) | 
**credential_id** | Option<**String**> |  | [optional]
**credential_family** | Option<**CredentialFamily**> |  (enum: x, linkedin, pinterest, reddit, meta, threads, tiktok, google_ads, google_business, youtube, x_ads, bluesky, mastodon, telegram) | [optional]
**credential_version** | Option<**i32**> |  | [optional]
**last_tested_at** | Option<**String**> |  | [optional]
**message** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


