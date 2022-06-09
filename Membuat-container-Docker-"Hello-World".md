Membuat container Docker sederhana yang menjalankan python script sederhana. Video bisa dilihat di https://youtu.be/mRQKARnHbqw

# Daftar Isi
- [Langkah 1: Buat direktori myapp dan pindah ke direktori baru](#langkah-1-buat-direktori-myapp-dan-pindah-ke-direktori-baru)
- [Langkah 2: Buat file myapp.py](#langkah-2-buat-file-myapppy)
- [Langkah 3: Buat file Dockerfile](#langkah-3-buat-file-dockerfile)
- [Langkah 4: Buat image](#langkah-4-buat-image)
- [Langkah 5: Jalankan container](#langkah-5-jalankan-container)

## Langkah 1: Buat direktori myapp dan pindah ke direktori baru
```Shell
mkdir myapp
cd myapp
```

## Langkah 2: Buat file myapp.py
Isi file myapp.py:

```python

if __name__ == '__main__':
    print('Hello world!')
```

## Langkah 3: Buat file Dockerfile
Isi file Dockerfile:

```Dockerfile
FROM python:3.7-alpine
COPY myapp.py ./myapp.py
CMD python myapp.py
```

## Langkah 4: Buat image
```
docker build -t myapp:v1 .
```

## Langkah 5: Jalankan container
```
docker run myapp:v1
```

Selesai!!!