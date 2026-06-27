# \QueueApi

All URIs are relative to *https://api.kavenio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_queue_slot_schedule**](QueueApi.md#create_queue_slot_schedule) | **POST** /v1/queue/slots | Create a queue schedule
[**delete_queue_slot_schedule**](QueueApi.md#delete_queue_slot_schedule) | **DELETE** /v1/queue/slots | Delete a queue schedule
[**get_next_queue_slot**](QueueApi.md#get_next_queue_slot) | **GET** /v1/queue/next-slot | Get next queue slot
[**list_queue_slots**](QueueApi.md#list_queue_slots) | **GET** /v1/queue/slots | List queue schedules
[**preview_queue_slots**](QueueApi.md#preview_queue_slots) | **GET** /v1/queue/preview | Preview queue slots
[**update_queue_slot_schedule**](QueueApi.md#update_queue_slot_schedule) | **PUT** /v1/queue/slots | Update a queue schedule



## create_queue_slot_schedule

> models::UpdateQueueSlotSchedule200Response create_queue_slot_schedule(create_queue_slot_schedule_request)
Create a queue schedule

Creates a reusable posting queue schedule for a profile.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_queue_slot_schedule_request** | [**CreateQueueSlotScheduleRequest**](CreateQueueSlotScheduleRequest.md) |  | [required] |

### Return type

[**models::UpdateQueueSlotSchedule200Response**](updateQueueSlotSchedule_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_queue_slot_schedule

> models::DeletePost200Response delete_queue_slot_schedule(profile_id, queue_id)
Delete a queue schedule

Deletes a reusable posting queue schedule by profile and queue ID.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**profile_id** | **String** |  | [required] |
**queue_id** | Option<**String**> |  | [required] |

### Return type

[**models::DeletePost200Response**](deletePost_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_next_queue_slot

> models::PreviewQueueSlots200Response get_next_queue_slot(profile_id, queue_id, after)
Get next queue slot

Returns the next scheduled posting slot for a profile queue. The response uses the queue preview shape with at most one slot.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**profile_id** | **String** |  | [required] |
**queue_id** | Option<**String**> |  |  |
**after** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  |  |

### Return type

[**models::PreviewQueueSlots200Response**](previewQueueSlots_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_queue_slots

> models::ListQueueSlots200Response list_queue_slots(profile_id, queue_id, all)
List queue schedules

Returns queue schedules for a profile, optionally filtered to one queue.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**profile_id** | Option<**String**> |  | [required] |
**queue_id** | Option<**String**> |  |  |
**all** | Option<**String**> |  |  |

### Return type

[**models::ListQueueSlots200Response**](listQueueSlots_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## preview_queue_slots

> models::PreviewQueueSlots200Response preview_queue_slots(profile_id, queue_id, count, after)
Preview queue slots

Returns upcoming scheduled times for a profile queue without creating posts.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**profile_id** | **String** |  | [required] |
**queue_id** | Option<**String**> |  |  |
**count** | Option<**i32**> |  |  |
**after** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  |  |

### Return type

[**models::PreviewQueueSlots200Response**](previewQueueSlots_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_queue_slot_schedule

> models::UpdateQueueSlotSchedule200Response update_queue_slot_schedule(update_queue_slot_schedule_request)
Update a queue schedule

Updates a reusable posting queue schedule and returns the resulting schedule.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_queue_slot_schedule_request** | [**UpdateQueueSlotScheduleRequest**](UpdateQueueSlotScheduleRequest.md) |  | [required] |

### Return type

[**models::UpdateQueueSlotSchedule200Response**](updateQueueSlotSchedule_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

