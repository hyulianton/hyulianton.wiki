Membuat container Docker sederhana yang menjalankan python script sderhana.

## Langkah 1: Buat direktori helloworld dan pindah ke direktori baru
```Shell
mkdir helloworld
cd helloworld
```

## Langkah 2: Buat file hello.py
Isi file hello.py:

```python

if __name__ == '__main__':
    print('Hello Docker world!')
```

## Langkah 3: Buat file Dockerfile
Isi file Dockerfile:

```Dockerfile
FROM python:3.7-slim
COPY requirements.txt ./requirements.txt
RUN pip install -r requirements.txt
COPY hello.py ./hello.py
ENTRYPOINT ["python", "hello.py"]
```

Langkah 4: Buat image
```
docker build -t helloworld:v1
```

Langkah 5: Jalankan container
```
docker run helloworld:v1
```

Selesai!!!