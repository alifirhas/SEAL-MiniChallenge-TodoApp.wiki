# Get Task

Digunakan untuk mengambil task

**URL** : `/task`

**Method** : `GET`

**Auth required** : Yes

**Permissions required** : None

**Contoh header**

```json
{
	"authorization": "bearer [token]",
}
```

**List query untuk filter**

- id: int (id task)
- status: 0 atau 1
- due_date: date
- start_date && end_date: date

**Contoh query pada URL**

```bash
# Filter by ID
http://localhost:8080/task?id=1
# Filter by status
http://localhost:8080/task?status=0
# FIlter by due_date
http://localhost:8080/task?due_date=2022-08-10
# Filter by between start_date and end_date
http://localhost:8080/task?start_date=2022-08-10&end_date=2022-08-13

```

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
    "status": 200,
    "message": "Task berhasil diambil",
    "task": [
        {
            "id": 1,
            "name": "tugas aa",
            "desc": "tugas kk",
            "status": false,
            "due_date": "2022-08-10T01:49:21.000Z",
            "due_time": null,
            "createdAt": "2022-08-11T08:40:01.000Z",
            "updatedAt": "2022-08-11T08:40:01.000Z",
            "userId": 1
        },
        {
            "id": 2,
            "name": "tugas aa",
            "desc": "tugas kk",
            "status": false,
            "due_date": "2022-08-10T01:49:21.000Z",
            "due_time": null,
            "createdAt": "2022-08-11T08:44:19.000Z",
            "updatedAt": "2022-08-11T08:44:19.000Z",
            "userId": 1
        },
    ]
}
```

## Error Response

**Condition** : Jika 'email' and 'password' salah.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    status: 400,
    message: "Terjadi masalah dalam pengambilan data task",
    error: error,
}
```
