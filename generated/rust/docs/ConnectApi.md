# \ConnectApi

All URIs are relative to *https://api.kavenio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**begin_connect**](ConnectApi.md#begin_connect) | **POST** /v1/connect/begin | Begin OAuth connect
[**complete_connect**](ConnectApi.md#complete_connect) | **POST** /v1/connect/complete | Complete OAuth connect
[**complete_hosted_connect_callback**](ConnectApi.md#complete_hosted_connect_callback) | **GET** /v1/connect/callback | Complete hosted OAuth callback
[**complete_token_connect**](ConnectApi.md#complete_token_connect) | **POST** /v1/connect/token | Complete token connect
[**connect_bluesky_credentials**](ConnectApi.md#connect_bluesky_credentials) | **POST** /v1/connect/bluesky/credentials | Connect Bluesky credentials
[**connect_telegram_credentials**](ConnectApi.md#connect_telegram_credentials) | **POST** /v1/connect/telegram/credentials | Connect Telegram credentials
[**list_connect_providers**](ConnectApi.md#list_connect_providers) | **GET** /v1/connect/providers | List connect providers
[**list_facebook_pages**](ConnectApi.md#list_facebook_pages) | **GET** /v1/connect/facebook/pages | List Facebook Pages
[**list_google_business_connect_locations**](ConnectApi.md#list_google_business_connect_locations) | **GET** /v1/connect/googlebusiness/locations | List Google Business connect locations
[**list_instagram_accounts**](ConnectApi.md#list_instagram_accounts) | **GET** /v1/connect/instagram/accounts | List Instagram accounts
[**list_linked_in_organizations**](ConnectApi.md#list_linked_in_organizations) | **GET** /v1/connect/linkedin/organizations | List LinkedIn organizations
[**list_pinterest_boards**](ConnectApi.md#list_pinterest_boards) | **GET** /v1/connect/pinterest/boards | List Pinterest boards
[**list_reddit_flairs**](ConnectApi.md#list_reddit_flairs) | **GET** /v1/connect/reddit/flairs | List Reddit flairs
[**list_reddit_subreddits**](ConnectApi.md#list_reddit_subreddits) | **GET** /v1/connect/reddit/subreddits | List Reddit subreddits
[**list_you_tube_channels**](ConnectApi.md#list_you_tube_channels) | **GET** /v1/connect/youtube/channels | List YouTube channels
[**list_you_tube_playlists**](ConnectApi.md#list_you_tube_playlists) | **GET** /v1/connect/youtube/playlists | List YouTube playlists
[**select_facebook_page**](ConnectApi.md#select_facebook_page) | **POST** /v1/connect/facebook/select-page | Select Facebook Page
[**select_google_business_location**](ConnectApi.md#select_google_business_location) | **POST** /v1/connect/googlebusiness/select-location | Select Google Business location
[**select_instagram_account**](ConnectApi.md#select_instagram_account) | **POST** /v1/connect/instagram/select-account | Select Instagram account
[**select_linked_in_organization**](ConnectApi.md#select_linked_in_organization) | **POST** /v1/connect/linkedin/select-organization | Select LinkedIn organization
[**select_pinterest_board**](ConnectApi.md#select_pinterest_board) | **POST** /v1/connect/pinterest/select-board | Select Pinterest board
[**select_you_tube_channel**](ConnectApi.md#select_you_tube_channel) | **POST** /v1/connect/youtube/select-channel | Select YouTube channel



## begin_connect

> models::BeginConnect200Response begin_connect(begin_connect_request)
Begin OAuth connect

Creates an OAuth connect session and returns the provider authorization URL.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**begin_connect_request** | [**BeginConnectRequest**](BeginConnectRequest.md) |  | [required] |

### Return type

[**models::BeginConnect200Response**](beginConnect_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## complete_connect

> models::CompleteConnect200Response complete_connect(complete_connect_request)
Complete OAuth connect

Completes an OAuth connect session using the provider authorization code.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**complete_connect_request** | [**CompleteConnectRequest**](CompleteConnectRequest.md) |  | [required] |

### Return type

[**models::CompleteConnect200Response**](completeConnect_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## complete_hosted_connect_callback

> complete_hosted_connect_callback(state, code, error)
Complete hosted OAuth callback

Handles provider OAuth redirects for hosted connect flows and redirects back to the Kavenio app with the connection result.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**state** | Option<**String**> |  |  |
**code** | Option<**String**> |  |  |
**error** | Option<**String**> |  |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## complete_token_connect

> models::CompleteConnect200Response complete_token_connect(complete_token_connect_request)
Complete token connect

Connects a provider that requires user-supplied token credentials. Raw tokens are accepted only in the request and are never returned.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**complete_token_connect_request** | [**CompleteTokenConnectRequest**](CompleteTokenConnectRequest.md) |  | [required] |

### Return type

[**models::CompleteConnect200Response**](completeConnect_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## connect_bluesky_credentials

> models::CompleteConnect200Response connect_bluesky_credentials(connect_bluesky_credentials_request)
Connect Bluesky credentials

Connects a Bluesky account using an identifier and app password. The app password is accepted only in the request and is never returned.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**connect_bluesky_credentials_request** | [**ConnectBlueskyCredentialsRequest**](ConnectBlueskyCredentialsRequest.md) |  | [required] |

### Return type

[**models::CompleteConnect200Response**](completeConnect_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## connect_telegram_credentials

> models::CompleteConnect200Response connect_telegram_credentials(connect_telegram_credentials_request)
Connect Telegram credentials

Connects a Telegram bot or chat using supplied credentials. The bot token is accepted only in the request and is never returned.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**connect_telegram_credentials_request** | [**ConnectTelegramCredentialsRequest**](ConnectTelegramCredentialsRequest.md) |  | [required] |

### Return type

[**models::CompleteConnect200Response**](completeConnect_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_connect_providers

> models::ListConnectProviders200Response list_connect_providers()
List connect providers

Returns social and ads providers available to the authenticated user.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::ListConnectProviders200Response**](listConnectProviders_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_facebook_pages

> models::ListFacebookPages200Response list_facebook_pages(account_id)
List Facebook Pages

Returns Facebook Pages available from a connected Facebook account.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | Option<**String**> |  | [required] |

### Return type

[**models::ListFacebookPages200Response**](listFacebookPages_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_google_business_connect_locations

> models::ListGoogleBusinessConnectLocations200Response list_google_business_connect_locations(account_id, page_size, page_token, search, filter)
List Google Business connect locations

Returns Google Business locations available during account connection.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**page_size** | Option<**i32**> |  |  |
**page_token** | Option<**String**> |  |  |
**search** | Option<**String**> |  |  |
**filter** | Option<**String**> |  |  |

### Return type

[**models::ListGoogleBusinessConnectLocations200Response**](listGoogleBusinessConnectLocations_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_instagram_accounts

> models::ListInstagramAccounts200Response list_instagram_accounts(account_id)
List Instagram accounts

Returns Instagram business or creator accounts available from a connected account.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListInstagramAccounts200Response**](listInstagramAccounts_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_linked_in_organizations

> models::ListLinkedInOrganizations200Response list_linked_in_organizations(account_id)
List LinkedIn organizations

Returns LinkedIn organizations available from a connected LinkedIn account.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListLinkedInOrganizations200Response**](listLinkedInOrganizations_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_pinterest_boards

> models::ListPinterestBoards200Response list_pinterest_boards(account_id)
List Pinterest boards

Returns Pinterest boards available from a connected Pinterest account.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListPinterestBoards200Response**](listPinterestBoards_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_reddit_flairs

> models::ListRedditFlairs200Response list_reddit_flairs(account_id, subreddit)
List Reddit flairs

Returns post flair choices for a connected Reddit account and subreddit.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |
**subreddit** | **String** |  | [required] |

### Return type

[**models::ListRedditFlairs200Response**](listRedditFlairs_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_reddit_subreddits

> models::ListRedditSubreddits200Response list_reddit_subreddits(account_id)
List Reddit subreddits

Returns Reddit subreddits available from a connected Reddit account.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListRedditSubreddits200Response**](listRedditSubreddits_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_you_tube_channels

> models::ListYouTubeChannels200Response list_you_tube_channels(account_id)
List YouTube channels

Returns YouTube channels available from a connected YouTube account.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListYouTubeChannels200Response**](listYouTubeChannels_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_you_tube_playlists

> models::ListYouTubePlaylists200Response list_you_tube_playlists(account_id)
List YouTube playlists

Returns YouTube playlists available from a connected YouTube account.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**account_id** | **String** |  | [required] |

### Return type

[**models::ListYouTubePlaylists200Response**](listYouTubePlaylists_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## select_facebook_page

> models::CompleteConnect200Response select_facebook_page(select_facebook_page_request)
Select Facebook Page

Selects a Facebook Page destination and attaches it to a profile.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**select_facebook_page_request** | [**SelectFacebookPageRequest**](SelectFacebookPageRequest.md) |  | [required] |

### Return type

[**models::CompleteConnect200Response**](completeConnect_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## select_google_business_location

> models::CompleteConnect200Response select_google_business_location(select_google_business_location_request)
Select Google Business location

Selects a Google Business location destination and attaches it to a profile.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**select_google_business_location_request** | [**SelectGoogleBusinessLocationRequest**](SelectGoogleBusinessLocationRequest.md) |  | [required] |

### Return type

[**models::CompleteConnect200Response**](completeConnect_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## select_instagram_account

> models::CompleteConnect200Response select_instagram_account(select_instagram_account_request)
Select Instagram account

Selects an Instagram account destination and attaches it to a profile.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**select_instagram_account_request** | [**SelectInstagramAccountRequest**](SelectInstagramAccountRequest.md) |  | [required] |

### Return type

[**models::CompleteConnect200Response**](completeConnect_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## select_linked_in_organization

> models::CompleteConnect200Response select_linked_in_organization(select_linked_in_organization_request)
Select LinkedIn organization

Selects a LinkedIn organization destination and attaches it to a profile.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**select_linked_in_organization_request** | [**SelectLinkedInOrganizationRequest**](SelectLinkedInOrganizationRequest.md) |  | [required] |

### Return type

[**models::CompleteConnect200Response**](completeConnect_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## select_pinterest_board

> models::CompleteConnect200Response select_pinterest_board(select_pinterest_board_request)
Select Pinterest board

Selects a Pinterest board destination and attaches it to a profile.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**select_pinterest_board_request** | [**SelectPinterestBoardRequest**](SelectPinterestBoardRequest.md) |  | [required] |

### Return type

[**models::CompleteConnect200Response**](completeConnect_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## select_you_tube_channel

> models::CompleteConnect200Response select_you_tube_channel(select_you_tube_channel_request)
Select YouTube channel

Selects a YouTube channel destination and attaches it to a profile.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**select_you_tube_channel_request** | [**SelectYouTubeChannelRequest**](SelectYouTubeChannelRequest.md) |  | [required] |

### Return type

[**models::CompleteConnect200Response**](completeConnect_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

