# Login

Digunakan untuk mengambil token login setelah registrasi

**URL** : `/user/login/`

**Method** : `POST`

**Auth required** : NO

**Contoh request**

```json
{
	"email": "gogo@gmail.com",
	"password": "1234"
}
```

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
{
	"status": 200,
	"token": "xxx"
}
}
```

## Error Response

**Condition** : Jika 'email' and 'password' salah.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
	"status": 409,
	"message": "Invalid email or password"
}
```
