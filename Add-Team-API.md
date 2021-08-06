## Description

This API is used to add New Team to the Tournament or Event

## Note

To All the subsequent requests to Sports API's Must Contain Authorization Token provided during login
in the header like the following:

```
Authorization: Bearer <auth_token>
```

#### Example

```
Authorization: Bearer abcdefghijklmnopqrstuvwxyz
```

### Adding a Team API

#### Request 

```
POST /namespace=olympics/rquest=add_team
```

#### Form Data

| Attribute | Description |
|-----------|-------------|
| team | Name of the Team to be added |

#### Response

| Status Code | Description |
|-----------|-------------|
| 200 | Added Team Successfully|
| 401 | No authorization Header or Invalid Token |
| 403 | Validity of Auth Token Expired |
| 400 |Incorrect or Missing Attribute |
| 409 |Team Name Already Exists |
| 405 |Method Not Acceptable |

#### Examples

200 OK

```
{
    "Message": "Team Added",
    "Country": "India-B",
    "Id": <Id of Row in DB>
}
```

401 Unauthorized

```

{
    "error": "Invalid Token"
}

```

403 Forbidden

```
{
    "error": "Expired Token"
}
```

400 Bad Request

```
{
    "Error": "Invalid Request"
}

```

409 Conflict 

```
{
    "Error": "Team Already Exist"
}
```

405 Method Not Accepted

```
{
    "Error": "Method Not Accepted"
}
```



