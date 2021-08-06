## Description

This API is used to Update a Medal for a Team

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
POST /namespace=olympics/rquest=add_medal
```

#### Form Data

| Attribute | Description |
|-----------|-------------|
| team | Name of the Team to which the medal belong |
| game | Name of the Game in which the country won the medal |
| medal | Gold or Silver or Bronze|


#### Response

| Status Code | Description |
|-----------|-------------|
| 200 | Medal Updated Successfully|
| 401 | No authorization Header or Invalid Token |
| 403 | Validity of token Expired|
| 400 |Incorrect or Missing Attribute |
| 409 |Team Not Found |
| 405 |Method Not Acceptable |


#### Examples 

200 OK

```
{
    "Message": "Medal Updated",
    "Team": "India",
    "Game": "Hockey",
    "Medal": "Bronze",
    "Gold": "0",
    "Silver": "0",
    "Bronze": 1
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
    "Error": "TeamNot Found"
}
```

405 Method Not Accepted

```
{
    "Error": "Method Not Accepted"
}
```