Welcome to the SEAL-MiniChallenge-TodoApp wiki!

## Setup server

1. Clone repository, bisa menggunakan github dekstop, gitkraken, atau yang lain

```bash 
git clone https://github.com/alifirhas/SEAL-MiniChallenge-TodoApp.git
```

2. Buka folder repository dalam terminal, menggunakan terminal vscode, powershell, cmd, atau terminal emulator.

```bash

# Contoh perintah di Linux
cd SEAL-MiniChallenge-TodoApp
code . # Membuka di vscode

```

3. Install node modules

```bash

npm install

```

4. Copy .env.example dan ubah namanya menjadi .env

```bash

cp .env.example .env

```

5. Sesuaikan nilai variable pada .env

```env

DATABASE_NAME = todo_db # Ubah nama database pada config/config.json, jika dirubah
DATABASE_USERNAME = root 
DATABASE_PASSWORD = 
DATABASE_HOST = localhost 
PORT = 8080 # Sesuaikan dengan port yang tersedia
SECRET_KEY = Hyem8kYLK6nHeyOoM58xjbHci1LmvogSVPGDJW5SQ399QaOicFUx6W3WwghhAK7iGMu3RvpDQdFr0UAJsAfrldGJwOsOJOdcNYjk

```

6. Hidupkan service XAMPP

![image](https://user-images.githubusercontent.com/32509276/184085950-8bcd5fb7-e346-45da-9827-f3792fb6f6d3.png)

7. Buat db pada localhost/phpmyadmin dengan nama todo_db

![image](https://user-images.githubusercontent.com/32509276/184086196-df343c4a-77d8-4317-8264-72977ae4b8c6.png)

6. Kembali ke terminal yang dibuka pada langkah nomor 2, jalankan perintah dibawah untuk melakukan database migration dan menjalankan server

```bash

npm run dev

```
7. Kemudian cek pada localhost tabel yang telah dibuat
![image](https://user-images.githubusercontent.com/32509276/184088695-36e50044-64f4-4808-a338-81218d9a5bf2.png)


***

End point pada dapat dilihat pada halaman [end point](https://github.com/alifirhas/SEAL-MiniChallenge-TodoApp/wiki/End-Point)

