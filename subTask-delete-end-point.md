# Delete subTask

Digunakan untuk menghapus subTask

**URL** : `/subtask`

**Method** : `DELETE`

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

## Success Response

**Code** : `200`

**Content example**

```json
{
    "status": 200,
    "message": "SubTask berhasil dihapus"
}
```

## Error Response

**Condition** : Jika ada kesalahan

**Code** : `400`

**Content** :

```json
{
    status: 400,
    message: "Terjadi masalah dalam penghapusan task",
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

