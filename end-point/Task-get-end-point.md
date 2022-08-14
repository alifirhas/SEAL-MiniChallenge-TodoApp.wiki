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
            "id": 5,
            "name": "tugas bb",
            "desc": "tugas kk",
            "status": true,
            "due_date": "2022-08-10T01:49:21.000Z",
            "due_time": null,
            "createdAt": "2022-08-14T13:37:14.000Z",
            "updatedAt": "2022-08-14T13:41:52.000Z",
            "userId": 3,
            "subtasks": [
                {
                    "id": 16,
                    "name": "tugas asd",
                    "desc": "tugas k12312k",
                    "status": true,
                    "due_date": "2022-08-10T01:49:21.000Z",
                    "due_time": null,
                    "createdAt": "2022-08-14T14:35:21.000Z",
                    "updatedAt": "2022-08-14T14:37:49.000Z",
                    "taskId": 5
                }
            ]
        },
        {
            "id": 7,
            "name": "halo",
            "desc": "tes",
            "status": false,
            "due_date": null,
            "due_time": null,
            "createdAt": "2022-08-14T14:51:36.000Z",
            "updatedAt": "2022-08-14T14:51:36.000Z",
            "userId": 3,
            "subtasks": []
        }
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
