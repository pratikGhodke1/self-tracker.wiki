## Status Service Endpoints
> GET /health

_Check application health status_
```
Status Code: 200
Response: "OK"
```

## User Service Endpoints
> POST /user

_Add a new user_
```
Request:
  {
      "first_name": "pratik",
      "last_name": "ghodke",
      "email": "pratik@outlook.com",
      "mobile": "123123123",
      "birth_date": "2001-01-16",
      "password": "password"
  }
```

```
Status Code: 201
Response:
  {
      "created_at": "2023-03-06T08:50:09",
      "email": "pratik@outlook.com",
      "id": 1,
      "mobile": "1231231231",
      "name": "pratik ghodke",
      "updated_at": "2023-03-06T08:50:09"
  }

ERROR RESPONSE

Status Code: 400
Response:
  {
      "message": "User with same email OR mobile already exists",
      "status": "FAILED"
  }
```

<hr>

> GET /user

_Get list of users_
```
Query Params:
  page=1
  items_per_page=10
```
```
Status Code: 200
Response:
  [list of users]
```

<hr>

> GET /user/<user_id: int>

_Get a single user by ID_
```
URL params:
  user_id (int)
```
```
Status Code: 200
Response:
{
    "created_at": "2023-03-06T08:50:09",
    "email": "pratik@outlook.com",
    "id": 1,
    "mobile": "1231231231",
    "name": "pratik ghodke",
    "updated_at": "2023-03-06T08:50:09"
}

ERROR RESPONSE

Status Code: 404
Response:
{
    "message": "User [112] does not exists",
    "status": "FAILED"
}
```

<hr>

> PUT /user/<user_id: int>

_Update a user by ID_
```
URL params:
  user_id (int)

Request (all optional):
  {
      "first_name": "pratik",
      "last_name": "ghodke",
      "email": "pratik@outlook.com",
      "mobile": "123123123",
      "birth_date": "2001-01-16",
      "password": "password"
  }
```

```
Status Code: 200
Response:
  {
      "message": "Updated User [1]",
      "status": "SUCCESS"
  }

ERROR RESPONSE

Status Code: 404
Response:
  {
      "message": "User [112] does not exists",
      "status": "FAILED"
  }
```

<hr>

> DELETE /user/<user_id: int>

_Delete a user by ID_
```
URL params:
  user_id (int)
```

```
Status Code: 204

ERROR RESPONSE

Status Code: 404
Response:
  {
      "message": "User [112] does not exists",
      "status": "FAILED"
  }
```