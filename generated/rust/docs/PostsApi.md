# \PostsApi

All URIs are relative to *https://api.kavenio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulk_upload_posts**](PostsApi.md#bulk_upload_posts) | **POST** /v1/posts/bulk-upload | Bulk upload posts
[**create_post**](PostsApi.md#create_post) | **POST** /v1/posts | Create a post
[**delete_post**](PostsApi.md#delete_post) | **DELETE** /v1/posts/{postId} | Delete a post
[**edit_published_post**](PostsApi.md#edit_published_post) | **POST** /v1/posts/{postId}/edit | Edit a published post
[**get_post**](PostsApi.md#get_post) | **GET** /v1/posts/{postId} | Get a post
[**list_posts**](PostsApi.md#list_posts) | **GET** /v1/posts | List posts
[**replace_post**](PostsApi.md#replace_post) | **PUT** /v1/posts/{postId} | Replace post fields
[**retry_post**](PostsApi.md#retry_post) | **POST** /v1/posts/{postId}/retry | Retry post publishing
[**unpublish_post**](PostsApi.md#unpublish_post) | **POST** /v1/posts/{postId}/unpublish | Unpublish a post
[**update_post**](PostsApi.md#update_post) | **PATCH** /v1/posts/{postId} | Update a post



## bulk_upload_posts

> models::BulkUploadPosts201Response bulk_upload_posts(bulk_upload_posts_request)
Bulk upload posts

Creates posts from CSV content and returns per-row creation or validation results.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**bulk_upload_posts_request** | [**BulkUploadPostsRequest**](BulkUploadPostsRequest.md) |  | [required] |

### Return type

[**models::BulkUploadPosts201Response**](bulkUploadPosts_201_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_post

> models::CreatePost201Response create_post(create_post_request)
Create a post

Creates a draft, scheduled post, queue-backed post, or immediate publish request depending on the payload fields.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_post_request** | [**CreatePostRequest**](CreatePostRequest.md) |  | [required] |

### Return type

[**models::CreatePost201Response**](createPost_201_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_post

> models::DeletePost200Response delete_post(post_id)
Delete a post

Deletes a post by ID and returns the deletion count.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**post_id** | **String** |  | [required] |

### Return type

[**models::DeletePost200Response**](deletePost_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## edit_published_post

> models::CreatePost201Response edit_published_post(post_id, edit_published_post_request)
Edit a published post

Applies supported lifecycle edits to published platform targets and returns the resulting post state.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**post_id** | **String** |  | [required] |
**edit_published_post_request** | [**EditPublishedPostRequest**](EditPublishedPostRequest.md) |  | [required] |

### Return type

[**models::CreatePost201Response**](createPost_201_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_post

> models::CreatePost201Response get_post(post_id)
Get a post

Returns a post by ID, including platform target state.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**post_id** | Option<**String**> |  | [required] |

### Return type

[**models::CreatePost201Response**](createPost_201_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_posts

> models::ListPosts200Response list_posts(profile_id, account_id, platform, status, search, from_date, to_date, page, limit)
List posts

Returns posts for the authenticated organization, optionally filtered by profile, account, platform, status, search text, or date range.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**profile_id** | Option<**String**> |  |  |
**account_id** | Option<**String**> |  |  |
**platform** | Option<**String**> |  |  |
**status** | Option<**String**> |  |  |
**search** | Option<**String**> |  |  |
**from_date** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  |  |
**to_date** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  |  |
**page** | Option<**i32**> |  |  |
**limit** | Option<**i32**> |  |  |

### Return type

[**models::ListPosts200Response**](listPosts_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## replace_post

> models::CreatePost201Response replace_post(post_id, replace_post_request)
Replace post fields

Updates editable fields on an existing post and returns the resulting post state.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**post_id** | **String** |  | [required] |
**replace_post_request** | [**ReplacePostRequest**](ReplacePostRequest.md) |  | [required] |

### Return type

[**models::CreatePost201Response**](createPost_201_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## retry_post

> models::CreatePost201Response retry_post(post_id, retry_post_request)
Retry post publishing

Retries failed platform targets for a post, optionally limited to specific target IDs.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**post_id** | **String** |  | [required] |
**retry_post_request** | [**RetryPostRequest**](RetryPostRequest.md) |  | [required] |

### Return type

[**models::CreatePost201Response**](createPost_201_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## unpublish_post

> models::CreatePost201Response unpublish_post(post_id, unpublish_post_request)
Unpublish a post

Starts unpublishing for published platform targets, optionally limited to specific target IDs.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**post_id** | **String** |  | [required] |
**unpublish_post_request** | [**UnpublishPostRequest**](UnpublishPostRequest.md) |  | [required] |

### Return type

[**models::CreatePost201Response**](createPost_201_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_post

> models::CreatePost201Response update_post(post_id, replace_post_request)
Update a post

Partially updates editable fields on an existing post and returns the resulting post state.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**post_id** | **String** |  | [required] |
**replace_post_request** | [**ReplacePostRequest**](ReplacePostRequest.md) |  | [required] |

### Return type

[**models::CreatePost201Response**](createPost_201_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

