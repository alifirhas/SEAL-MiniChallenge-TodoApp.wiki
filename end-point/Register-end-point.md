# Register

Digunakan untuk membuat akun untuk digunakan pada login 

**URL** : `/user/register/`

**Method** : `POST`

**Auth required** : NO

**Contoh request**

```json
{
	"name": "Captain fantasy"
	"email": "fireking@fantasy.com",
	"password": "1234"
}
```

## Success Response

**Code** : `201`

**Content example**

```json
{
	"status": 201,
	"message": "User Created"
}
```

## Error Response

**Condition** : Jika field tidak lengkap

**Code** : `400 BAD REQUEST`

**Content example**
```
```

**Condition** : Jika email telah dimiliki

**Code** : `409`

**Content example**
```json
{
	status: 409,
	message: "email has been taken",
}
```