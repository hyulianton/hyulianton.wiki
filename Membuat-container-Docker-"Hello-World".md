Membuat container Docker sederhana yang menjalankan python script sderhana.

# Daftar Isi
- [Langkah 1: Buat direktori helloworld dan pindah ke direktori baru](#langkah-1-buat-direktori-helloworld-dan-pindah-ke-direktori-baru)
- [Langkah 2: Buat file hello.py](#langkah-2--buat-file-hellopy)
- [Langkah 3: Buat file Dockerfile](#langkah-3--buat-file-dockerfile)
- [Langkah 4: Buat image](#langkah-4--buat-image)
- [Langkah 5: Jalankan container](#langkah-5--jalankan-container)

## Langkah 1: Buat direktori helloworld dan pindah ke direktori baru
```Shell
mkdir helloworld
cd helloworld
```

## Langkah 2: Buat file hello.py
Isi file hello.py:

```python

if __name__ == '__main__':
    print('Hello world!')
```

## Langkah 3: Buat file Dockerfile
Isi file Dockerfile:

```Dockerfile
FROM python:3.7-slim
COPY hello.py ./hello.py
CMD python hello.py
```

## Langkah 4: Buat image
```
docker build -t helloworld:v1 .
```

## Langkah 5: Jalankan container
```
docker run helloworld:v1
```

Selesai!!!