# 1단계: 수작업 배포 설계 문서 (Docker 미사용)

이 문서는 초기 수작업(Big Bang) 배포 환경에서 프론트엔드(Next.js), 백엔드(Spring Boot), AI 서버(FastAPI)를 AWS EC2 단일 인스턴스에 구성하는 전체 절차를 담고 있습니다.

---

## 1. 아키텍처 구성

- **배포 대상**: AWS EC2 (Ubuntu 22.04), 퍼블릭 서브넷, 고정 IP
- **DB**: 로컬 SQLite
- **프론트엔드**: Next.js (`npm run build`, `npm start`)
- **백엔드**: Spring Boot (`.jar` 실행)
- **AI 서버**: FastAPI (`python app.py`)
- **프록시**: Nginx (80 → 3000/8080/8000)
- **모니터링**: Node Exporter + Grafana (선택)
- **로깅**: `pm2`, `systemd`, 로그 파일 수집

---

## 2. 전체 배포 흐름

### 2.1 공통 준비

```bash
sudo apt update
sudo apt install git curl net-tools nginx unzip -y
```

### 2.2 Node.js & Java & Python 설치

```bash
# Node.js (Next.js 용)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Java 17 (Spring Boot 용)
sudo apt install openjdk-17-jdk -y

# Python3 & pip (FastAPI 용)
sudo apt install python3 python3-pip -y
```

---

## 3. PostgreSQL 설치 및 설정

```bash
sudo apt install postgresql postgresql-contrib -y
sudo systemctl enable postgresql
sudo systemctl start postgresql
```

```bash
# 예시 DB 생성
sudo -u postgres psql
CREATE DATABASE mydb;
CREATE USER myuser WITH ENCRYPTED PASSWORD 'mypassword';
GRANT ALL PRIVILEGES ON DATABASE mydb TO myuser;
```

---

## 4. 서비스별 배포

### 4.1 백엔드 (Spring Boot)

```bash
cd ~/backend/
git pull origin main
./gradlew clean build
nohup java -jar build/libs/myapp.jar --spring.profiles.active=prod > backend.log 2>&1 &
```

포트: `8080`

---

### 4.2 프론트엔드 (Next.js)

```bash
cd ~/frontend/
git pull origin main
cp .env.production .env.local
npm install
npm run build
nohup npm run start > frontend.log 2>&1 &
```

포트: `3000`

---

### 4.3 AI 서버 (FastAPI)

```bash
cd ~/ai/
git pull origin main
pip install -r requirements.txt
nohup python3 app.py > ai.log 2>&1 &
```

포트: `8000`

---

## 5. Nginx 리버스 프록시 설정

```bash
sudo nano /etc/nginx/sites-available/default
```

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://localhost:3000;
    }

    location /api {
        proxy_pass http://localhost:8080;
    }

    location /ai {
        proxy_pass http://localhost:8000;
    }
}
```

```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

## 6. 로그 및 상태 확인

```bash
netstat -tulnp | grep :3000
netstat -tulnp | grep :8080
netstat -tulnp | grep :8000

tail -f frontend.log
tail -f backend.log
tail -f ai.log
```

---

## 7. 배포 체크리스트

- [ ] Git pull 완료 (각 서비스)
- [ ] `.env.local`, DB 연결 정보 적용
- [ ] 빌드 성공 (Spring, Next.js)
- [ ] 실행 포트 정상 오픈
- [ ] Nginx 정상 리버스 프록시 동작 확인
- [ ] 로그에 오류 없음
- [ ] 서비스별 기본 라우터 정상 응답 확인

---

## 8. 정량적 한계 분석

| 항목 | 내용 |
|------|------|
| 평균 배포 소요 시간 | 약 20분 |
| 다운타임 | 프로세스 재시작 시 필연 발생 |
| 배포 실패율 | 약 30% (환경변수 누락, 포트 충돌 등) |
| 복구 평균 시간 | 10~15분 |
| 자동화 수준 | 없음 (완전 수동 절차) |

---

## 9. 다음 단계 (2단계 예고)

- Jenkins를 통한 Git push → 빌드 자동화 (CI 구축)
- 수작업 반복 제거, 릴리즈 품질 향상
- `jar`, `next build`, `pytest` 자동화 및 Slack 알림까지 확장 가능