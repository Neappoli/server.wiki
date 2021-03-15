# POST Requests

## Table of Contents

* POST [/submitIssue](https://github.com/Neappoli/Neappoli-Flutter/wiki/API-Endpoints#post-submitissue)
* POST [/mailchimpUpdateSubscription](https://github.com/Neappoli/Neappoli-Flutter/wiki/API-Endpoints#post-mailchimpUpdateSubscription)
* GET [/getIssueAttributes](https://github.com/Neappoli/Neappoli-Flutter/wiki/API-Endpoints#get-getissueattributes)
* GET [/getAllIssueCategories](https://github.com/Neappoli/Neappoli-Flutter/wiki/API-Endpoints#get-getallissuecategories)
* GET [/closeSR](https://github.com/Neappoli/Neappoli-Flutter/wiki/API-Endpoints#get-closesr)
* GET [/getSRObjectFromCityID](https://github.com/Neappoli/Neappoli-Flutter/wiki/API-Endpoints#get-getSRObjectFromCityID)
* GET [/statusCheck](https://github.com/Neappoli/Neappoli-Flutter/wiki/API-Endpoints#get-statuscheck)
* GET [/getAllOpenSRs](https://github.com/Neappoli/Neappoli-Flutter/wiki/API-Endpoints#get-getAllOpenSRs)
* GET [/getSr](https://github.com/Neappoli/Neappoli-Flutter/wiki/API-Endpoints#get-getSr)
* GET [/getStats](https://github.com/Neappoli/Neappoli-Flutter/wiki/API-Endpoints#get-getStats)
* DELETE [/deleteSR](https://github.com/Neappoli/Neappoli-Flutter/wiki/API-Endpoints#delete-deletesr)

## POST /submitIssue

### Endpoints

| Environment | Endpoint                                                     |
| ----------- | ------------------------------------------------------------ |
| Dev         | https://us-central1-pheonix-5196f.cloudfunctions.net/submitIssue |
| Production  | https://us-central1-neappoli-prod.cloudfunctions.net/submitIssue |


### Description

This endpoint enables us to post service requests to the city the user is currently in. 

**Note:** if the issue is the ward of a sponsor, returns a sponsor detail object containing the information to display to the user.

#### Content-Type

The request body for this endpoint has to be **multipart form**. Make sure you set it as such in the request headers, setting it as anything else will not work.

### Body

| Param          | Description                                                  |
| -------------- | ------------------------------------------------------------ |
| service_code   | The service code of the service request currently being filled by the user. |
| address_string | The address string of the pin.                               |
| attributes     | The Object that has the necessary attributes required by the getAttributesForIssue Endpoint as keys and values for those attributes as Object values. |
| lat            | The latitude of the pin.                                     |
| long           | The longitude of the pin.                                    |
| first_name     | The first name of the user sending the request.              |
| last_name      | The last name of the user sending the request.               |
| email          | The email of the user sending the request.                   |
| phone          | Phone number of the user sending the request.                |
| service_name   | The name of the service request the user just filled.        |
| user_id        | UUID of the current user.                                    |
| description    | The description the user provided of the service needed.     |
| category       | The category of the service request the user just filled.    |
| city           | The city of the pin, returned by the getAllCategories endpoint. |
| image          | The image the user attached to the service request.          |

### Response Expected

**Note:** the `councillor` is only present in a sponsored area


```json
[
    {
        "service_request_id": "201807005412",
        "uuid": "3AD8BD00-D17D-11E8-89FF-CFC80C876A5F",
        "service_notice": "This type of request will ...",
        "councillor": {
            "name": "First Last",
            "link": "http://kitchissippiward.ca",
            "ward": "Kitchissippi",
            "photoURL": "https://pbs.twimg.com/profile_images/991987088873566209/Zw-pWHwg_400x400.jpg"
        }
    }
]
```

## POST /mailchimpUpdateSubscription

### Description

This endpoint subscribes or unsubscribes the given user to the newsletters MailChimp list. It can be called from the app or as a webhook from MailChimp directly.

#### Content-Type

The request body for this endpoint has to be `application/json`.

### Body

| Param             | Description                                                  |
| ----------------- | ------------------------------------------------------------ |
| data[email]       | The email of the user to update. The `email` is in a `data` object. See example below. |
| type              | Can be `subscribe` or `unsubscribe`                          |
| userId (optional) | The user ID from the firebase database. This is optional, but increases efficiency. |

```json
{
  "data": {
  	"email": "kquin039@uottawa.ca"
  },
  "type": "subscribe",
  "userId": "VHJwPndJmfchkwESJctoE7Ep6ou1"
}
```


### Response Expected

| Response code | Description                                                  |
| ------------- | ------------------------------------------------------------ |
| 200 or 204    | The Function successfully updated the user subscription status. |
| 400           | Bad request                                                  |


# GET Requests

## GET /getIssueAttributes

### Description

This endpoint grabs the attributes needed for the provided service request.

### URL Query Parameters

| Param     | Description                                                  | Supported values |
| --------- | ------------------------------------------------------------ | ---------------- |
| serviceId | The service id of the service request that needs to be filled by the user. | ex: ` 2000031-1` |
| city      | The city where the pin has been set.                         |                  |

### Response Expected

``` javascript
[
    {
        "variable": true,
        "code": "client_address_string_req",
        "datatype": "string",
        "required": true,
        "datatypeDescription": null,
        "order": 6,
        "description": "Client postal address",
        "values": []
    },
    {
        "variable": true,
        "code": "client_address_id_req",
        "datatype": "string",
        "required": true,
        "datatypeDescription": null,
        "order": 7,
        "description": "Client address id",
        "values": []
    },
    {
        "variable": true,
        "code": "cmb_councillorcheckbox",
        "datatype": "singlevaluelist",
        "required": true,
        "datatypeDescription": null,
        "order": 12,
        "description": "I consent to provide my personal information",
        "values": [
            {
                "key": "Yes_No.No",
                "name": "No"
            },
            {
                "key": "Yes_No.Yes",
                "name": "Yes"
            }
        ]
    },
    {
        "variable": false,
        "code": "contact_info_req",
        "datatype": "string",
        "required": true,
        "datatypeDescription": null,
        "order": 13,
        "description": "Reminder: This service request requires your contact information, failure to provide this will result in an error",
        "values": []
    }
]
```

## GET /getAllIssueCategories

### Description

This endpoint grabs the categories for the given lat and long, and given the home address. It performs an address ID lookup for the given `client_address`, as some SRs are not available for non-Ottawa citizens.

### URL Query Parameters

| Param          | Description                      | Example                    |
| -------------- | -------------------------------- | -------------------------- |
| lat            | The latitude of the placed pin.  | 45.421530                  |
| long           | The longitude of the placed pin. | -75.697193                 |
| client_address | The client's home address        | 123 Random Ave |

### Response Expected

``` javascript

    {
    "city": "ottawa",
    "categories": {
        "categoryObject": {
            "Parking": [
                {
                    "metadata": true,
                    "type": "realtime",
                    "serviceCode": "2000031-1",
                    "serviceName": "Disabled parking spaces",
                    "description": "Use this service to report a specific parking issue:\n\n- Disabled parking spaces\n\nPlease note that your contact information (first name, last name, phone number, email and address) is mandatory for this service. You can call 311 at any time for help if you experience difficulties completing this request from your mobile device. For all emergency requests call 3-1-1. If this service is not available to you please call 613-580-2400.",
                    "keywords": [
                        "disabled",
                        "accessible",
                        "handicapped",
                        "permit",
                        "parking",
                        "illegal"
                    ]
                }
            ]
        },
        "categoryGroups": [
            "Parking",
            "Property damage or maintenance",
            "Road maintenance",
            "Parks and trees",
            "Garbage and recycling",
            "Noise",
            "Animals and pets",
            "Health and safety"
        ]
    }
}
//There is much more to this response
```


## GET /statusCheck

### Description

Checks the city of Ottawa (for now) for any closed issues and sends a notification to the author of the request. Then moves the request from open to closed in our database.

### Response expected

A `200` response code.

## GET /closeSR

### Description

This endpoint is mainly used for development purposes. It closes the SR with the given uuid and notifies the user. Calling this endpoint simulates the case when an issue is closed at the city level.

### URL Parameters

| Param  | Description                                                  | Example                                |
| ------ | ------------------------------------------------------------ | -------------------------------------- |
| uuid   | The uuid of the opened issue to close                        | `32D3FBF0-9763-11E8-9E1F-8545B0EF8287` |
| secret | The secret password to be able to call this endpoint. This secret is set to `NEAPPOLI_API_KEY` |

## GET /getSRObjectFromCityID

### Description

This endpoint is used to return the SR objects from their respective id of the City (not the key we have in the database).

### URL Parameters

| Param      | Description                                                  | Example                        |
| ---------- | ------------------------------------------------------------ | ------------------------------ |
| requestIds | An **array** of service request IDs from the city.           | `[201810155401, 201810181002]` |
| secret     | The secret password to be able to call this endpoint. This secret is set to the environment variable `NEAPPOLI_API_KEY` | `abc12345`                 |

### Response Expected

```json
{
    "serviceRequests": [
        {
            "addressLine": "720 King Edward Ave, Ottawa, ON K1N 6N5, Canada",
            "category": "Parking",
            "city": "ottawa",
            "dateClosed": "",
            "dateOpen": "2018-10-16T22:10:02+00:00",
            "description": "Tap to edit",
            "lat": 45.42087992324547,
            "lon": -75.68022004075662,
            "photoURL": "",
            "serviceCode": "2000031-1",
            "serviceName": "Disabled parking spaces",
            "serviceNotice": "This type of request will normally be reviewed by November 15, 2018. However, where requests are determined by the City to be of an urgent nature and require the City to respond on a priority basis for public safety reasons, these will be dealt with promptly.  Also note that depending on the complexity of the matter, the road classification, or if the location is on private or non-municipal property, some Service Requests can require more time to complete.",
            "serviceRequestID": "201810181002",
            "status": "open",
            "submittedBy": {
                "userId": "4yDkYATnKCYrhXSwrQv0WIwzyqm2",
                "email": "gt@gmail.com"
            },
            "key": "3AC05860-D190-11E8-BF56-DF0BA3CF61F5"
        },
        {...}
    ]
}
```

## GET /getAllOpenSRs

### Description

This endpoint is used to return an array of all the currently open SRs. It is being used by the web interface.

### Response Expected

```json
[
    {
        "addressLine": "",
        "category": "Parks and trees",
        "city": "ottawa",
        "dateClosed": "",
        "dateOpen": "2019-06-24T00:13:26+00:00",
        "description": "Hggguu",
        "lat": 45.38232412034995,
        "lon": -75.75992066413164,
        "photoURL": "",
        "serviceCode": "2000353-1",
        "serviceName": "City Trees - Insect Infestation",
        "serviceNotice": "This type of request will normally be reviewed by July 23, 2019. However, where requests are determined by the City to be of an urgent nature and require the City to respond on a priority basis for public safety reasons, these will be dealt with promptly.  Also note that depending on the complexity of the matter, the road classification, or if the location is on private or non-municipal property, some Service Requests can require more time to complete.",
        "serviceRequestID": "201906201327",
        "status": "open",
        "submittedBy": "VHJwPndJmfchkwESJctoE7Ep6ou1",
        "id": "E35D5DD0-9614-11E9-8BC1-2FEDEF22F64E"
    },
    {
			...
    },
]
```

## GET /getSr

### Description

This endpoint is used to get a particular SR by the given `id`. The `id` is the one from our database, and **not** the city.

### URL Parameters

| Param | Description                  | Example                                |
| ----- | ---------------------------- | -------------------------------------- |
| id    | The uuid of the issue to get | `32D3FBF0-9763-11E8-9E1F-8545B0EF8287` |

### Expected response

```json
{
        "addressLine": "",
        "category": "Parks and trees",
        "city": "ottawa",
        "dateClosed": "",
        "dateOpen": "2019-06-24T00:13:26+00:00",
        "description": "Hggguu",
        "lat": 45.38232412034995,
        "lon": -75.75992066413164,
        "photoURL": "",
        "serviceCode": "2000353-1",
        "serviceName": "City Trees - Insect Infestation",
        "serviceNotice": "This type of request will normally be reviewed by July 23, 2019. However, where requests are determined by the City to be of an urgent nature and require the City to respond on a priority basis for public safety reasons, these will be dealt with promptly.  Also note that depending on the complexity of the matter, the road classification, or if the location is on private or non-municipal property, some Service Requests can require more time to complete.",
        "serviceRequestID": "201906201327",
        "status": "open",
        "submittedBy": "VHJwPndJmfchkwESJctoE7Ep6ou1",
        "id": "E35D5DD0-9614-11E9-8BC1-2FEDEF22F64E"
}
```

## GET /getStats

### Description

This endpoint gives the statistics required by the dashboard.

### Expected response

```json
{
    "currentlyOpen": 36,
    "currentlyClosed": 7,
    "accsOpen": 8
}
```



## DELETE /deleteSR

### Description

This endpoint deletes an SR from the All SRs node, Open SRs, Closed SRs and the refernce of its author.

### URL Parameters

| Param  | Description                                                  | Example                                |
| ------ | ------------------------------------------------------------ | -------------------------------------- |
| uuid   | The uuid of the issue to delete                              | `32D3FBF0-9763-11E8-9E1F-8545B0EF8287` |
| secret | The secret password to be able to call this endpoint. This secret is set to `NEAPPOLI_API_KEY`. |
