# SuccessResponseInvitationListResponseE7ebca9


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**SuccessResponseInvitationListResponseE7ebca9InvitationListResponse**](SuccessResponseInvitationListResponseE7ebca9InvitationListResponse.md) | Response payload | 
**status** | **str** | Response status | [optional] [default to 'success']

## Example

```python
from highway_sdk.models.success_response_invitation_list_response_e7ebca9 import SuccessResponseInvitationListResponseE7ebca9

# TODO update the JSON string below
json = "{}"
# create an instance of SuccessResponseInvitationListResponseE7ebca9 from a JSON string
success_response_invitation_list_response_e7ebca9_instance = SuccessResponseInvitationListResponseE7ebca9.from_json(json)
# print the JSON string representation of the object
print(SuccessResponseInvitationListResponseE7ebca9.to_json())

# convert the object into a dict
success_response_invitation_list_response_e7ebca9_dict = success_response_invitation_list_response_e7ebca9_instance.to_dict()
# create an instance of SuccessResponseInvitationListResponseE7ebca9 from a dict
success_response_invitation_list_response_e7ebca9_from_dict = SuccessResponseInvitationListResponseE7ebca9.from_dict(success_response_invitation_list_response_e7ebca9_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


