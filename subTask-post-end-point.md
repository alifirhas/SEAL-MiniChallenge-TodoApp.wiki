# Create subTask

Digunakan untuk membuat subtask

**URL** : `/subtask`

**Method** : `POST`

**Auth required** : Yes

**Permissions required** : None

**Contoh request**

```json
{
    "name": "bikin repo",
    "desc": "ads",
    "due_date": "2022-08-10 08:49:21",
    //taskId adalah parent task
    "taskId": 5
}
```

## Success Response

**Code** : `200`

**Content example**

```json
{
    "status": 201,
    "message": "SubTask Created",
    "subTask": {
        "status": false,
        "id": 14,
        "name": "bikin repo",
        "desc": "ads",
        "taskId": 5,
        "updatedAt": "2022-08-14T14:29:38.607Z",
        "createdAt": "2022-08-14T14:29:38.607Z"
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
    message: "Terjadi masalah dalam pembuatan subtask",
    error: error,
}
```
