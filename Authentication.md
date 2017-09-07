## Authentication

Each user in Buggy must be logged in to access the application. When the user has logged in, a secure cookie is created between the API and the web UI.
The cookie value is generated with a random-generated salt, a user-defined key length and iterations count and applied to a PBKDF2 algorithm with a SHA512 digest. Then the salt is hex-encoded and added in prefix of the generated hex hash.

### Example of Request

`POST /api/user/login`

```json
{
    "username": "foo",
    "password": "bar
}
```

### Response OK

```
{
    "success": true
}
```

> The cookie is automatically joined to the HTTP response (Secure, Http-Only, 24-Hour Lifetime).

### Response KO

```
{
    "success": false,
    "error": "Bad credentials",
    "errorCode": "BE-001"
}
```

> All errors emitted by the API are structured the same :
>  * The `success` flag
>  * The `error` text (in english only)
>  * The `errorCode` code which is translated in the client app

### Protection

If the username is correct and after `n` failed login attempts, the account is locked and must be unlocked by the administrator.