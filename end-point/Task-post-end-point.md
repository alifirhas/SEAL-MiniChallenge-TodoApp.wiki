# Create Task

Digunakan untuk membuat task

**URL** : `/task`

**Method** : `POST`

**Auth required** : Yes

**Permissions required** : None

**Contoh request**

```json
{
    "name": "tugas aa",
    "desc": "tugas kk",
    "due_date": "2022-08-10 08:49:21"
}
```

## Success Response

**Code** : `200`

**Content example**

```json
{
    "status": 200,
    "message": "Task berhasil dibuat",
    "task": {
        "id": 9,
        "name": "tugas aa",
        "desc": "tugas kk",
        "status": false,
        "due_date": "2022-08-10T01:49:21.000Z",
        "userId": 1,
        "updatedAt": "2022-08-11T08:44:24.619Z",
        "createdAt": "2022-08-11T08:44:24.619Z"
    }
}
```

## Error Response

**Condition** : Jika ada kesalahan

**Code** : `400`

**Content** :

```json
{
    status: 400,
    message: "Terjadi masalah dalam pembuatan task",
    error: error,
}
```
