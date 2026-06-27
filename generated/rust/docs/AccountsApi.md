# \AccountsApi

All URIs are relative to *https://api.kavenio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**check_account_health**](AccountsApi.md#check_account_health) | **POST** /v1/accounts/{accountId}/health | Check account health
[**disconnect_account**](AccountsApi.md#disconnect_account) | **POST** /v1/accounts/{accountId}/disconnect | Disconnect an account
[**get_account**](AccountsApi.md#get_account) | **GET** /v1/accounts/{accountId} | Get a connected account
[**list_accounts**](AccountsApi.md#list_accounts) | **GET** /v1/accounts | List connected accounts
[**move_account**](AccountsApi.md#move_account) | **POST** /v1/accounts/{accountId}/move | Move a connected account
[**refresh_tik_tok_creator_info**](AccountsApi.md#refresh_tik_tok_creator_info) | **POST** /v1/accounts/{accountId}/tiktok/creator-info | Refresh TikTok creator info
[**replace_account**](AccountsApi.md#replace_account) | **PUT** /v1/accounts/{accountId} | Replace account fields
[**update_account**](AccountsApi.md#update_account) | **PATCH** /v1/accounts/{accountId} | Update a connected account



## check_account_health

> models::CheckAccountHealth200Response check_account_health(account_id)
Check account health

Refreshes account health and readiness information for a connected account.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::CheckAccountHealth200Response**](checkAccountHealth_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## disconnect_account

> models::DisconnectAccount200Response disconnect_account(account_id)
Disconnect an account

Disconnects a connected account and returns the resulting account state.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::DisconnectAccount200Response**](disconnectAccount_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_account

> models::GetAccount200Response get_account(account_id)
Get a connected account

Returns one connected account by ID.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | Option<**String**> |  | [required] |

### Return type

[**models::GetAccount200Response**](getAccount_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_accounts

> models::ListAccounts200Response list_accounts(profile_id, platform, status, limit, cursor)
List connected accounts

Returns connected social accounts for the authenticated organization.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**profile_id** | Option<**String**> |  |  |
**platform** | Option<**String**> |  |  |
**status** | Option<**String**> |  |  |
**limit** | Option<**i32**> |  |  |
**cursor** | Option<**String**> |  |  |

### Return type

[**models::ListAccounts200Response**](listAccounts_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## move_account

> models::GetAccount200Response move_account(account_id, move_account_request)
Move a connected account

Moves a connected account to another profile.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**move_account_request** | [**MoveAccountRequest**](MoveAccountRequest.md) |  | [required] |

### Return type

[**models::GetAccount200Response**](getAccount_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## refresh_tik_tok_creator_info

> models::RefreshTikTokCreatorInfo200Response refresh_tik_tok_creator_info(account_id)
Refresh TikTok creator info

Refreshes TikTok creator information and posting readiness for a connected account.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::RefreshTikTokCreatorInfo200Response**](refreshTikTokCreatorInfo_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## replace_account

> models::GetAccount200Response replace_account(account_id, replace_account_request)
Replace account fields

Updates editable connected account fields. Public metadata updates must not include provider credential fields.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**replace_account_request** | [**ReplaceAccountRequest**](ReplaceAccountRequest.md) |  | [required] |

### Return type

[**models::GetAccount200Response**](getAccount_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_account

> models::GetAccount200Response update_account(account_id, replace_account_request)
Update a connected account

Partially updates editable connected account fields. Public metadata updates must not include provider credential fields.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**replace_account_request** | [**ReplaceAccountRequest**](ReplaceAccountRequest.md) |  | [required] |

### Return type

[**models::GetAccount200Response**](getAccount_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

