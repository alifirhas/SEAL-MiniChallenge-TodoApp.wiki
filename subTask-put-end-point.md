# Update subTask

Digunakan untuk membuat subtask

**URL** : `/subtask`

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

- id: int (id subtask)

**Contoh parameter pada URL**

```bash
# Filter by ID
http://localhost:8080/subtask/1
```
**Contoh request**

```json
{
    "name": "tugas asd",
    "desc": "tugas k12312k",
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
    "message": "SubTask berhasil diperbarui"
}
```

## Error Response

**Condition** : Jika ada kesalahan

**Code** : `400`

**Content** :

```json
{
    status: 400,
    message: "Terjadi masalah dalam pembaruan subtask",
    error: error,
}
```

**Condition** : Jika id subtask tidak ditemukan

**Code** : `400`

**Content** :

```json
{
    status: 400,
    message: "SubTask tidak ditemukan"
}
```
