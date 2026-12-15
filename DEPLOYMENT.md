# Deployment Workflow - hello-platform

## 1. Prasyarat
- Docker Desktop (atau Docker Engine) terpasang
- Akun Docker Hub dengan akses push ke repositori hello-platform
- Akses server target (pada praktik: mesin lokal Windows)

## 2. Build image
docker build -t mayaalnabe/hello-platform:v1.0.0 .

## 3. Push ke registry
docker login -u mayaalnabe
docker push mayaalnabe/hello-platform:v1.0.0
docker tag mayaalnabe/hello-platform:v1.0.0 mayaalnabe/hello-platform:latest
docker push mayaalnabe/hello-platform:latest

## 4. Deploy (jalankan container)
docker pull mayaalnabe/hello-platform:v1.0.0
docker run -d -p 3000:3000 --name hello-platform mayaalnabe/hello-platform:v1.0.0

## 5. Verifikasi (health check)
curl http://localhost:3000/health   # harus mengembalikan OK
curl http://localhost:3000          # harus mengembalikan JSON

## 6. Rollback (jika bermasalah)
docker stop hello-platform && docker rm hello-platform
docker run -d -p 3000:3000 --name hello-platform mayaalnabe/hello-platform:<versi-sebelumnya>

## 7. Otomasi (CI/CD)
Setiap push ke branch main memicu GitHub Actions (.github/workflows/ci.yml)
yang otomatis build dan push image dengan tag = commit SHA dan latest.