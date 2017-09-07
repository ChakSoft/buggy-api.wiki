## User

The client app can call the API to get the user details as his last and first names, his avatar, and his rights.

### Request example

`GET /api/user`
`Cookie[bugsess] = XXXX`

### Response OK

```json
{
    "username": "Foo",
    "email": "foo@bar.baz",
    "firstName": "Foo",
    "lastName": "Bar",
    "avatar": "https://path/to/my/avatar.jpg",
    "projects": []
}
```

### Response KO

If the cookie is expired or invalid, the error `BE-002 "Invalid Authentication Token"` is raised.