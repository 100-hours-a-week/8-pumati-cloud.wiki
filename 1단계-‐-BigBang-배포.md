# 1단계: EC2 기반 수작업 배포 설계 (5대 구성, PostgreSQL 포함)

이 문서는 프론트, 백엔드, AI, DB, 모니터링 구성을 각기 다른 EC2에 수작업으로 배포하는 구조를 설명합니다.  
Docker 미사용, 수작업 기반, 로그 및 지표는 모두 오픈소스(Grafana + Prometheus + Loki) 기반으로 수집합니다.

---

## 🔧 전체 EC2 구성

| EC2 번호 | 역할 | 주요 구성 요소 |
|----------|------|----------------|
| EC2-1 | 프론트 + Nginx | Next.js, Nginx (정적 서빙 + 리버스 프록시) |
| EC2-2 | 백엔드 A + DB | Spring Boot, PostgreSQL |
| EC2-3 | 백엔드 B | Spring Boot (로드밸런싱 대상) |
| EC2-4 | AI 서버 | FastAPI |
| EC2-5 | 모니터링 | Prometheus, Grafana, Loki |

---

## 📦 공통 준비 스크립트 (`init-common.sh`)

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl unzip net-tools htop
```

---

## 📦 EC2-1: 프론트 + Nginx

```bash
# Node.js 설치
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs nginx

# 앱 빌드 및 실행
git clone https://github.com/your-org/frontend.git
cd frontend
cp .env.production .env.local
npm install && npm run build

# 백그라운드 실행
nohup npm run start > frontend.log 2>&1 &

# Nginx 설정 (/etc/nginx/sites-available/default)
sudo nano /etc/nginx/sites-available/default
# → backend, ai, frontend 로드밸런싱 설정 포함
sudo nginx -t && sudo systemctl reload nginx
```

---

## 📦 EC2-2: 백엔드 A + PostgreSQL

```bash
# Java 설치
sudo apt install openjdk-17-jdk -y

# PostgreSQL 설치
sudo apt install postgresql postgresql-contrib -y
sudo systemctl enable postgresql && sudo systemctl start postgresql

# DB 초기화
sudo -u postgres psql
# CREATE DATABASE mydb;
# CREATE USER myuser WITH PASSWORD 'mypassword';
# GRANT ALL PRIVILEGES ON DATABASE mydb TO myuser;

# 백엔드 실행
git clone https://github.com/your-org/backend.git
cd backend
./gradlew clean build
nohup java -jar build/libs/myapp.jar --spring.profiles.active=prod > backend.log 2>&1 &
```

---

## 📦 EC2-3: 백엔드 B (로드밸런싱 대상)

```bash
sudo apt install openjdk-17-jdk -y
git clone https://github.com/your-org/backend.git
cd backend
./gradlew clean build
nohup java -jar build/libs/myapp.jar --spring.profiles.active=prod > backend.log 2>&1 &
```

---

## 📦 EC2-4: AI 서버 (FastAPI)

```bash
sudo apt install python3 python3-pip -y
git clone https://github.com/your-org/ai.git
cd ai
pip install -r requirements.txt
nohup python3 app.py > ai.log 2>&1 &
```

---

## 📦 EC2-5: 모니터링 서버

```bash
# Prometheus 설치
wget https://github.com/prometheus/prometheus/releases/download/v2.51.2/prometheus-2.51.2.linux-amd64.tar.gz
tar xvf prometheus-*.tar.gz
mv prometheus-*/ prometheus

# Grafana 설치
sudo apt install -y apt-transport-https software-properties-common
sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
sudo apt update && sudo apt install grafana -y
sudo systemctl start grafana-server && sudo systemctl enable grafana-server

# Loki 설치 (via binary)
wget https://github.com/grafana/loki/releases/download/v2.9.4/loki-linux-amd64.zip
unzip loki-linux-amd64.zip && chmod +x loki-linux-amd64
./loki-linux-amd64 -config.file=loki-config.yaml
```

---

## 📊 로그/지표 수집 구조

- 모든 EC2에 `node_exporter` 설치 → Prometheus에서 수집
- 각 서버 로그 (`*.log`) → Loki로 수집
- Grafana는 Prometheus + Loki 둘 다 대시보드에 연동

---

## ✅ 배포 체크리스트

- [ ] 모든 EC2 인바운드 포트 확인 (3000, 8080, 8000, 5432, 9090 등)
- [ ] 프론트에서 백엔드, AI 서버 경로 연동 확인
- [ ] DB 접속 및 쿼리 확인
- [ ] Prometheus `/targets`, Grafana `/login` 정상 접근
- [ ] 로그 파일들이 Loki에 수집되고 있는지 확인

---

## 🚀 다음 단계 (2, 3단계 예고)

- Jenkins를 EC2-5 또는 별도 서버에 설치
- Git push 시 백/AI/프론트 빌드 → 대상 EC2에 배포 자동화 (CI/CD)