# Login

Digunakan untuk mengambil token login setelah registrasi

**URL** : `/user/login/`

**Method** : `POST`

**Auth required** : NO

**Data constraints**

```json
{
"email": "irhasalif@gmail.com",
	"password": "1234"
}
```

**Data example**

```json
{
    "username": "iloveauth@example.com",
    "password": "abcd1234"
}
```

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
    "token": "93144b288eb1fdccbe46d6fc0f241a51766ecd3d"
}
```

## Error Response

**Condition** : If 'username' and 'password' combination is wrong.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "non_field_errors": [
        "Unable to login with provided credentials."
    ]
}
```
