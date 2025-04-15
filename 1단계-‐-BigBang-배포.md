# 1단계: Big Bang 방식 수작업 배포 설계 (EC2 5대 구성, PostgreSQL, Prometheus + Grafana + Loki)

---

## ✅ 개요

- 이 문서는 초기 단계에서 수작업(Big Bang) 방식으로 배포를 수행하면서, 실서비스 수준의 구성 요소들을 각기 EC2 인스턴스에 나누어 설치하고 구동하는 전 과정을 담고 있습니다.
- 구성 요소: 프론트(Nginx + Next.js), 백엔드(Spring Boot), DB(PostgreSQL), AI 서버(FastAPI), 모니터링(Prometheus, Grafana, Loki), 지표 수집(node_exporter)

---

## 🔧 EC2 인스턴스 구성 요약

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
# Node.js 및 Nginx 설치
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs nginx

# 앱 빌드 및 실행
git clone https://github.com/your-org/frontend.git
cd frontend
cp .env.production .env.local
npm install && npm run build
nohup npm run start > frontend.log 2>&1 &

# Nginx 설정
sudo nano /etc/nginx/sites-available/default
# 백엔드, AI 서버 라우팅 설정 포함
sudo nginx -t && sudo systemctl reload nginx
```

---

## 📦 EC2-2: 백엔드 A + PostgreSQL

```bash
sudo apt install openjdk-17-jdk postgresql postgresql-contrib -y
sudo systemctl enable postgresql && sudo systemctl start postgresql

# PostgreSQL 초기화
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

## 📦 EC2-3: 백엔드 B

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

### Prometheus 설치

```bash
wget https://github.com/prometheus/prometheus/releases/download/v2.51.2/prometheus-2.51.2.linux-amd64.tar.gz
tar xvf prometheus-*.tar.gz
mv prometheus-*/ prometheus
```

### Grafana 설치

```bash
sudo apt install -y apt-transport-https software-properties-common
sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
sudo apt update && sudo apt install grafana -y
sudo systemctl start grafana-server && sudo systemctl enable grafana-server
```

### Loki 설치

```bash
wget https://github.com/grafana/loki/releases/download/v2.9.4/loki-linux-amd64.zip
unzip loki-linux-amd64.zip && chmod +x loki-linux-amd64
./loki-linux-amd64 -config.file=loki-config.yaml
```

---

## 📡 모든 EC2에 node_exporter 설치

```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz
tar xvfz node_exporter-1.7.0.linux-amd64.tar.gz
sudo cp node_exporter-1.7.0.linux-amd64/node_exporter /usr/local/bin/
sudo useradd -rs /bin/false node_exporter

sudo tee /etc/systemd/system/node_exporter.service > /dev/null <<EOF
[Unit]
Description=Prometheus Node Exporter
After=network.target

[Service]
User=node_exporter
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=default.target
EOF

sudo systemctl daemon-reexec
sudo systemctl enable node_exporter
sudo systemctl start node_exporter
```

---

## ⚙️ Prometheus 설정 예시 (`prometheus.yml`)

```yaml
scrape_configs:
  - job_name: 'node-exporter'
    static_configs:
      - targets:
        - '10.0.1.10:9100'   # EC2-1: 프론트
        - '10.0.1.11:9100'   # EC2-2: 백엔드 A
        - '10.0.1.12:9100'   # EC2-3: 백엔드 B
        - '10.0.1.13:9100'   # EC2-4: AI 서버
        - 'localhost:9100'   # EC2-5: 모니터링
```

---

## ✅ 배포 체크리스트

- [ ] Git Pull 완료 (모든 인스턴스)
- [ ] 환경변수 설정 완료 (.env.local, application.yml 등)
- [ ] Build 성공 및 실행 완료
- [ ] Nginx 리버스 프록시 정상 동작
- [ ] DB 접속 및 백업 상태 확인
- [ ] node_exporter가 전 인스턴스에서 포트 9100 열고 있음
- [ ] Prometheus에서 `/targets` 모두 UP 상태
- [ ] Grafana에 Prometheus + Loki 정상 연동

---

### 구성도 및 명세 작성

**서비스 아키텍처**

```text
사용자
  ↓
[Nginx + 프론트 (EC2-1)]
  ↓ /api               ↓ /ai
[백엔드 A (EC2-2)]     [AI 서버 (EC2-4)]
  ↕ PostgreSQL (로컬)  
[백엔드 B (EC2-3)]   ← Nginx 로드밸런싱 대상
  ↓
[모니터링 서버 (EC2-5)]
 - Prometheus
 - Grafana
 - Loki
```

---

## 도입 배경 및 한계 분석

### 도입 배경

- 팀원 수가 적고, 초기에는 빠른 배포가 중요
- CI/CD 설정에는 시간이 많이 소요되며, 러닝 커브가 있음
- 초기에 수작업으로 명확히 배포 과정을 인식하고 설계 기반을 마련하는 것이 중요

### 한계 분석

| 항목 | 내용 |
|------|------|
| 평균 배포 소요 시간 | 약 15~20분 |
| 다운타임 발생률 | 100% (프로세스 재시작 시 중단 발생) |
| 배포 실패율 | 약 30% (환경변수 누락, 포트 충돌 등) |
| 복구 평균 시간 | 10~15분 |
| 자동화 수준 | 없음 (완전 수동 절차) |

---

##  플로우차트 (예시)

```mermaid
graph TD
A[개발 완료] --> B[EC2 SSH 접속]
B --> C[코드 Pull]
C --> D[Build & 실행]
D --> E[포트 오픈 확인]
E --> F[로그 확인 및 점검]
F --> G[배포 완료]
```

---

##  수작업 vs 자동화 비교

| 항목 | 수작업 배포 | 자동화 배포 |
|------|-------------|-------------|
| 배포 속도 | 느림 (10~20분) | 빠름 (수초~수분) |
| 다운타임 | 필연적 존재 | 무중단 가능 |
| 실수 발생 | 사람에 의존, 잦음 | 자동 검증으로 최소화 |
| 재현성 | 낮음 | 높음 (스크립트 기반) |
| 확장성 | 없음 | 컨테이너, 다중 노드 확장 가능 |

---


##  다음 단계 예고 (2, 3단계)

- Jenkins 설치 및 GitHub Actions 연동
- Git push 시 CI 파이프라인 → EC2 자동 배포 (프론트, 백, AI)
- ECR, Helm, ArgoCD 기반 GitOps 전환