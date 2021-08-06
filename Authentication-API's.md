
### Signup API

#### Request

```
POST /namespace=auth/rquest=login
```

#### Form Data
| Attribute | Description |
|-----------|-------------|
| username | Any username that must be alphanumeric |
| email | Any Valid Email |
| password | valid password greater than 8 characters  |

#### Response 
| Status Code | Description |
| ----------- | ----------- |
|  200  |Signup Success|
|  409  |Username or Email already Exists|
|  400  |Not all Attribute are Availabe|
|  405  |Method Not Allowed|

#### Examples

200 OK

```
{
    "Status": "Signup Success",
    "User": "Jeeva",
    "Email": "jpranesh14@gmail.co"
}
```

409 Conflict

```
{
    "status": "Signup Failed",
    "Message": "Email already exists"
}

{
    "status": "Signup Failed",
    "Message": "Username already exists"
}

```

400 Bad Request

```
{
    "Status": "Insufficient Data",
    "Message": "Provide All Data"
}
```

405 Method Not Allowed

```
{
    "Message": "Method Not Allowed"
}
```


### Login API

#### Request 

```
POST /namespace=auth/rquest=login
```

#### Form data
| Attribute | Description |
|-----------|-------------|
| email | Email provided during Signup|
| password | Password Provided during Signup|

#### Response
| Status Code | Description |
|-----------|-------------|
|200| Login Success |
|403| Password Mismatch or User Not Found |
|400| All Attributes not available |
|405| Method Not Accepted |

#### Examples

200 OK

```
{
    "Message": "Login Success",
    "Data": {
        "Username": "Jeeva14",
        "Email": "jpranesh14@gmail.com",
        "Token": "<Authentication Token>"
    }
}
```

403 Forbidden

```
{
    "Error": "Password Mismatch"
}

{
    "Error": "User Not found"
}

```

405 Method Not Accepted 

```
{
    "Error": "Method Not Accepted"
}
```

