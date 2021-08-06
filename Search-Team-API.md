## Description 

This API is used to Search for Stats of a Specifc Team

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
POST /namespace=olympics/rquest=search
```

#### Form Data

| Attribute | Description |
|-----------|-------------|
| team | Name of the Team to search|

#### Response

| Status Code | Description |
|-----------|-------------|
| 200 | Team Details Found Successfully|
| 401 | No authorization Header or Invalid Token |
| 400 |Incorrect or Missing Attribute |
| 403 |Validity of Auth Token Expired |
| 409 |Team Not Found |
| 405 |Method Not Acceptable |

#### Examples

200 OK

```
{
    "Country": "Afghanistan",
    "Gold": {
        "Count": "1",
        "Game": []
    },
    "Silver": {
        "Count": "0",
        "Game": []
    },
    "Bronze": {
        "Count": "0",
        "Game": []
    }
}
```

400 Bad Request

```
{
    "Error": "Invalid Request"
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

409 Conflict

```
{
    "Error": "Team Not Found"
}
```

405 Method Not Accepted

```
{
    "Error": "Method Not Accepted"
}
```