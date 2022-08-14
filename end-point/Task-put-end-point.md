# Update Task

Digunakan untuk membuat task

**URL** : `/task`

**Method** : `PUT`

**Auth required** : Yes

**Permissions required** : None

**Contoh header**

```json
{
	"authorization": "bearer [token]",
}
```
**List parameter**

- id: int (id task)

**Contoh parameter pada URL**

```bash
# Filter by ID
http://localhost:8080/task/1
```
**Contoh request**

```json
{
    "name": "tugas bb",
    "desc": "tugas kk",
    "status": 1,
    "due_date": "2022-08-10 08:49:21"
}
```

## Success Response

**Code** : `200`

**Content example**

```json
{
    "status": 200,
    "message": "Task berhasil diperbarui",
    "task": [
        1
    ]
}
```

## Error Response

**Condition** : Jika ada kesalahan

**Code** : `400`

**Content** :

```json
{
    status: 400,
    message: "Terjadi masalah dalam pembaruan task",
    error: error,
}
```

**Condition** : Jika id task tidak ditemukan

**Code** : `400`

**Content** :

```json
{
    status: 400,
    message: "Task tidak ditemukan"
}
```

