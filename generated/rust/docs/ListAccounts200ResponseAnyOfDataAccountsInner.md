# ListAccounts200ResponseAnyOfDataAccountsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**String**> |  | 
**organization_id** | **String** |  | 
**profile_id** | Option<**String**> |  | 
**platform** | **Platform** |  (enum: twitter, facebook, instagram, linkedin, tiktok, youtube, threads, reddit, pinterest, bluesky, mastodon, googlebusiness, telegram, snapchat, discord, whatsapp, metaads, googleads, tiktokads, linkedinads, pinterestads, xads) | 
**provider_account_id** | **String** |  | 
**username** | Option<**String**> |  | [optional]
**display_name** | Option<**String**> |  | [optional]
**profile_picture** | Option<**String**> |  | [optional]
**profile_url** | Option<**String**> |  | [optional]
**parent_account_id** | Option<**String**> |  | [optional]
**enabled** | **bool** |  | 
**is_active** | **bool** |  | 
**status** | **Status** |  (enum: connected, disconnected, needs_reconnect, revoked) | 
**token_expires_at** | Option<**String**> |  | [optional]
**scopes** | **Vec<String>** |  | 
**permissions** | **Vec<String>** |  | 
**metadata** | **std::collections::HashMap<String, serde_json::Value>** |  | 
**readiness** | Option<[**models::ListFacebookPages200ResponseAnyOfDataReadiness**](ListFacebookPages200ResponseAnyOfDataReadiness.md)> |  | [optional]
**ad_accounts_cache_expires_at** | Option<**String**> |  | [optional]
**last_error** | Option<**String**> |  | [optional]
**last_health_checked_at** | Option<**String**> |  | [optional]
**created_by** | **String** |  | 
**created_at** | **String** |  | 
**updated_at** | **String** |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


