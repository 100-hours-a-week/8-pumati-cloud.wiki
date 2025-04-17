# 1단계: Big Bang 방식 수작업 배포 설계 (EC2 3대 구성, PostgreSQL)

---

## ✅ 개요

- 이 문서는 초기 단계에서 수작업(Big Bang) 방식으로 배포를 수행하면서, 실서비스 수준의 구성 요소들을 각기 EC2 인스턴스에 나누어 설치하고 구동하는 전 과정을 담고 있습니다.
- 구성 요소: 프론트(Next.js), 백엔드(Spring Boot), AI 서버(FastAPI), DB(PostgreSQL - 백엔드 및 AI 서버에 각각 설치)

# 1단계: Big Bang 방식 수작업 배포 설계 (EC2 3대 구성, PostgreSQL)

---

## ✅ 개요

- 이 문서는 초기 단계에서 수작업(Big Bang) 방식으로 배포를 수행하면서, 실서비스 수준의 구성 요소들을 각기 EC2 인스턴스에 나누어 설치하고 구동하는 전 과정을 담고 있습니다.
- 구성 요소: 프론트(Next.js), 백엔드(Spring Boot), AI 서버(FastAPI), DB(PostgreSQL - 백엔드 및 AI 서버에 각각 설치)
- 도메인 구성: Route53에서 관리하는 도메인 사용 (example.com) - 도메인은 나중에 정해지면 수정
- 트래픽 흐름: 프론트엔드 서버에 Nginx를 설치하여 SSL 처리 및 백엔드/AI 서버로 API 요청 라우팅

---

## 🔄 전체 배포 프로세스 개요

### 1️⃣ 인프라 준비 단계
1. AWS 콘솔에서 EC2 인스턴스 3대 생성
   - EC2-1: 프론트엔드 + Nginx 서버 (t3.small)
   - EC2-2: 백엔드 + PostgreSQL 서버 (t3.medium)
   - EC2-3: AI 서버 + PostgreSQL 서버 (t3.medium 또는 GPU 인스턴스)
2. 각 EC2에 탄력적 IP 할당 (고정 IP 확보)
3. 보안 그룹 설정
   - EC2-1: 80, 443, 22, 3000 포트 개방
   - EC2-2: 8080, 22, 5432(내부망) 포트 개방
   - EC2-3: 5000, 22, 5432(내부망) 포트 개방
4. Route53에서 도메인 설정 (프론트엔드 서버 IP로 연결)

### 2️⃣ 서버 설정 준비 단계
1. 각 EC2 인스턴스의 IP 주소를 기반으로 Nginx 설정 파일 작성
2. Let's Encrypt SSL 인증서 발급 준비
3. 각 서버 환경 변수 파일 준비 (.env.production, application.yml 등)
4. 백업 및 롤백 스크립트 준비

### 3️⃣ 서버 구성 단계
1. 각 EC2 인스턴스에 필요한 소프트웨어 설치
   - 모든 서버: 기본 도구 (curl, unzip, net-tools 등)
   - EC2-1: Node.js, Nginx, Let's Encrypt
   - EC2-2: Java, PostgreSQL
   - EC2-3: Python, PostgreSQL
2. 데이터베이스 초기 설정
   - 백엔드 DB 생성 및 사용자 권한 설정
   - AI 서버 DB 생성 및 사용자 권한 설정

### 4️⃣ 애플리케이션 배포 단계
1. 각 서버에 코드 배포
   - 프론트엔드: Next.js 애플리케이션 빌드 및 실행
   - 백엔드: Spring Boot 애플리케이션 빌드 및 실행
   - AI 서버: FastAPI 애플리케이션 설치 및 실행
2. Nginx 설정 적용 및 SSL 인증서 설치
3. 도메인 연결 확인 및 SSL 동작 확인

### 5️⃣ 검증 및 모니터링 단계
1. 주요 기능 통합 테스트
2. 서버 모니터링 설정
3. 백업 스크립트 검증

---

## 🔧 EC2 인스턴스 구성 요약

| EC2 번호 | 역할 | 주요 구성 요소 |
|----------|------|----------------|
| EC2-1 | 프론트 + Nginx(SSL) | Next.js, Nginx |
| EC2-2 | 백엔드 + DB | Spring Boot, PostgreSQL |
| EC2-3 | AI 서버 + DB | FastAPI, PostgreSQL |

---

## 📦 EC2-1: 프론트 + Nginx

2. Nginx 설정 파일 예시 (로컬 개발 환경에서 작성)
```nginx
server {
    listen 80;
    server_name example.com www.example.com;
    
    # SSL 설정은 certbot이 자동으로 구성합니다
    
    # Next.js 프론트엔드 서버로 요청 전달
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
    
    # 백엔드 API 요청 프록시
    location /api/ {
        proxy_pass http://{EC2-2-IP}:8080/api/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    # AI 서버 API 요청 프록시
    location /ai-api/ {
        proxy_pass http://{EC2-3-IP}:5000/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
# 기본 시스템 업데이트
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl unzip net-tools htop

# Node.js 설치
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Nginx 설치 및 설정
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx

# Let's Encrypt 인증서 설치
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d example.com -d www.example.com

# 코드 전송 (로컬 개발 환경에서 실행)
scp -r -i ~/.ssh/my-key.pem ./frontend/ ubuntu@{EC2-1-IP}:~/frontend/

# Nginx 설정 파일 전송 (로컬 개발 환경에서 실행)
scp -i ~/.ssh/my-key.pem ./nginx/nginx.conf ubuntu@{EC2-1-IP}:/tmp/
sudo mv /tmp/nginx.conf /etc/nginx/sites-available/default

# 앱 빌드 및 실행 (EC2에서 실행)
cd ~/frontend
cp .env.production .env.local
npm install && npm run build
nohup npm run start > frontend.log 2>&1 &

# Nginx 설정 적용
sudo nginx -t
sudo systemctl reload nginx
```

---

## 📦 EC2-2: 백엔드 + PostgreSQL

```bash
# 기본 시스템 업데이트
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl unzip net-tools htop

# Java 및 PostgreSQL 설치
sudo apt install openjdk-17-jdk postgresql postgresql-contrib -y
sudo systemctl enable postgresql && sudo systemctl start postgresql

# PostgreSQL 초기화
sudo -u postgres psql
# CREATE DATABASE backend_db;
# CREATE USER backend_user WITH PASSWORD 'backend_password';
# GRANT ALL PRIVILEGES ON DATABASE backend_db TO backend_user;

# 코드 전송 (로컬 개발 환경에서 실행)
scp -r -i ~/.ssh/my-key.pem ./backend/ ubuntu@{EC2-2-IP}:~/backend/

# 백엔드 실행 (EC2에서 실행)
cd ~/backend
./gradlew clean build
nohup java -jar build/libs/myapp.jar --spring.profiles.active=prod > backend.log 2>&1 &
```

---

## 📦 EC2-3: AI 서버 + PostgreSQL

```bash
# 기본 시스템 업데이트
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl unzip net-tools htop

# Python 및 PostgreSQL 설치
sudo apt install python3 python3-pip postgresql postgresql-contrib -y
sudo systemctl enable postgresql && sudo systemctl start postgresql

# PostgreSQL 초기화
sudo -u postgres psql
# CREATE DATABASE ai_db;
# CREATE USER ai_user WITH PASSWORD 'ai_password';
# GRANT ALL PRIVILEGES ON DATABASE ai_db TO ai_user;

# 코드 전송 (로컬 개발 환경에서 실행)
scp -r -i ~/.ssh/my-key.pem ./ai/ ubuntu@{EC2-3-IP}:~/ai/

# AI 서버 실행 (EC2에서 실행)
cd ~/ai
pip install -r requirements.txt
nohup python3 app.py > ai.log 2>&1 &
```

---

## 📦 Route53 및 도메인 설정

1. Route53 호스팅 영역 설정 (AWS 콘솔)
   - AWS 콘솔에 로그인 후 Route53 서비스로 이동
   - '호스팅 영역 생성' 버튼 클릭
   - 도메인 이름(example.com) 입력 및 공개 호스팅 영역 선택
   - 호스팅 영역 생성 버튼 클릭
   - 생성된 호스팅 영역에서 '레코드 생성' 버튼 클릭
   - 다음 정보로 A 레코드 생성:
     - 레코드 이름: example.com (루트 도메인)
     - 레코드 타입: A
     - 값: {EC2-1-IP} (프론트엔드 서버 IP 주소)
     - TTL: 300
   - '레코드 생성' 버튼 클릭
   - 동일한 방식으로 www.example.com에 대한 A 레코드도 생성

2. 도메인 네임서버 설정
   - Route53 호스팅 영역에 표시된 네임서버(NS) 정보를 확인
   - 도메인 등록 대행사 사이트에 로그인
   - 도메인 관리 페이지에서 네임서버 설정으로 이동
   - Route53에서 제공한 네임서버 4개를 등록
   - 변경사항 저장
   - DNS 전파에는 최대 48시간이 소요될 수 있지만, 보통 몇 시간 내에 적용됨

---

## ✅ 배포 체크리스트

### 1. 사전 준비 체크

- [ ] 소스코드 SCP 전송 완료 (모든 인스턴스)
- [ ] 환경변수 설정 완료 (.env.local, application.yml 등)
- [ ] 배포 전 DB 백업 완료
- [ ] Route53 도메인 설정 확인
- [ ] SSL 인증서 유효성 확인

### 2. 배포 과정 체크

- [ ] Build 성공 및 실행 완료
- [ ] 각 서버 프로세스 정상 실행 여부 확인 (`ps -ef | grep [프로세스명]`)
- [ ] 서비스 포트 LISTEN 상태 확인 (`netstat -tuln | grep [포트번호]`)
- [ ] Nginx 설정 문법 검사 (`sudo nginx -t`)
- [ ] Nginx 재시작 성공 (`sudo systemctl reload nginx`)

### 3. 배포 후 검증 체크

- [ ] 프론트엔드 페이지 로딩 테스트 (브라우저 접속)
- [ ] HTTPS 연결 정상 동작 확인 (브라우저 자물쇠 아이콘)
- [ ] API 엔드포인트 접속 테스트 (`curl` 또는 Postman 사용)
- [ ] 각 서버의 DB 접속 및 쿼리 실행 테스트
- [ ] 주요 기능 동작 확인 (로그인, 데이터 조회, AI 모델 추론 등)
- [ ] 네트워크 연결성 확인 (서버 간 통신 테스트)

### 4. 롤백 준비 체크

- [ ] 이전 버전 소스코드 백업 유지
- [ ] Nginx 설정 백업 유지
- [ ] 롤백 스크립트 준비 완료
- [ ] 롤백 책임자 지정

---

## 도입 배경 및 한계 분석

### 기술 도입 배경

- **서버별 데이터베이스 분리:** 백엔드와 AI 서버는 각각 독립적인 PostgreSQL 인스턴스를 사용하여 데이터 격리와 안정성을 확보했습니다. 이는 각 서비스의 데이터 접근 패턴이 다르고, 한 서비스의 DB 부하가 다른 서비스에 영향을 주지 않도록 설계한 것입니다.

- **PostgreSQL 선택:** SQLite는 오토스케일링이 힘들다는 단점이 있어 추후 확장에 불리한 점이 있고, MySQL 대비 복잡한 쿼리 처리와 JSON 데이터 타입 지원이 우수하고, 트랜잭션 및 동시성 처리에 강점이 있어 선택했습니다. 특히 AI 서비스와 연계되는 데이터 처리에 유리합니다.

- **AI 서버 분리:** 리소스 집약적인 AI 연산 작업을 별도 서버로 분리하여 백엔드 서버의 부하를 줄이고, 필요 시 GPU 인스턴스로 쉽게 전환할 수 있도록 설계했습니다. AI 모델의 학습 데이터와 추론 결과를 저장하기 위해 전용 PostgreSQL 데이터베이스를 사용합니다.

- **Nginx 선택:** AWS ALB나 Cloudflare와 같은 대안이 있음에도 Nginx를 선택한 이유는 다음과 같습니다:
  - **비용 효율성:** ALB는 월 20-30달러의 기본 비용이 발생하지만, Nginx는 EC2 인스턴스 내에서 추가 비용 없이 운영 가능합니다.
  - **단일 진입점 구성:** 프론트엔드 서버가 모든 트래픽의 진입점 역할을 하며, Nginx가 백엔드와 AI 서버로 요청을 라우팅합니다.
  - **자체 SSL 관리:** Let's Encrypt와 연동하여 무료 SSL 인증서를 손쉽게 관리할 수 있습니다.
  
- **Big Bang 배포 방식 채택:** 초기 개발 단계에서는 빠른 기능 검증이 중요하고, 인프라 구축에 리소스를 많이 투입하기보다 핵심 기능 개발에 집중하기 위해 수작업 배포 방식을 채택했습니다. 사용자 수가 적고(정말 많으면 일 평균 100명 수준) 배포 빈도가 낮은(주 2-3회) 현 상황에서는 적합한 방식입니다.

### 한계 분석

| 항목 | 내용 | 구체적 사례 |
|------|------|-------------|
| 평균 배포 소요 시간 | 약 15~20분 | 3개 서버에 각각 SSH 접속 후 코드 전송, 빌드, 실행까지 평균 5-7분/서버 소요 |
| 다운타임 발생률 | 100% | 모든 배포 시 서비스 전체 중단 발생, 백엔드 재시작 시 평균 45초 다운타임 발생 |
| 배포 실패율 | 약 30%(추정) | 수동으로 명령어 입력, 각각의 파트 개발자들이 직접 scp로 파일을 옮겨야 함 |
| 복구 평균 시간 | 10~15분 | 문제 파악 5분, 수정 및 재배포 5-10분 소요 |
| 수동 작업 오류 | 월 평균 4-5회 | 잘못된 서버에 배포, 설정 파일 누락, 잘못된 버전 배포 등 |
| 롤백 시간 | 평균 12분 | 이전 버전으로 롤백 시 전체 프로세스 반복 필요 |
| 배포 기록 관리 | 수동 문서화 | 배포 이력, 변경사항이 개발자의 메모에 의존 |
| SSL 인증서 갱신 | 수동 갱신 필요 | Let's Encrypt 인증서 90일마다 갱신 필요, 자동화 스크립트 부재 시 만료 위험 |

### Nginx vs AWS ALB vs Cloudflare 비교

| 기능 | Nginx | AWS ALB | Cloudflare |
|------|-------|---------|------------|
| 초기 비용 | 무료 (EC2 비용만 발생) | 월 $20-30 기본 비용 | 무료 티어 사용 가능 |
| 트래픽 비용 | EC2 네트워크 비용만 발생 | 처리 트래픽당 비용 발생 | 무료 티어 제한 있음 |
| 확장성 | 수동 확장 | 자동 확장 | 글로벌 네트워크 활용 |
| 구성 복잡도 | 중간 (설정 파일 직접 관리) | 낮음 (AWS 콘솔에서 관리) | 낮음 (대시보드에서 관리) |
| 기능 제어 | 매우 세밀한 제어 가능 | 제한적인 커스터마이징 | 제한적인 커스터마이징 |
| 관리 부담 | 높음 (패치, 보안 직접 관리) | 낮음 (AWS 관리형) | 낮음 (Cloudflare 관리형) |
| 적합한 상황 | 초기 스타트업, 비용 민감, 세밀한 제어 필요 | 대규모 트래픽, AWS 생태계 활용 | 글로벌 서비스, DDoS 보호 필요 |

### 예상되는 문제점

1. **사용자 증가 시 다운타임 영향 확대:** 현재 사용자 수 기준으로는 영향이 제한적이나, 사용자 수가 많아지면 UX에 영향을 줄 수 있음
2. **배포 빈도 증가 시 운영 부담 급증:** 주 5회 이상 배포 시 수작업 배포에 따른 운영 부담 급증 예상
3. **확장성 한계:** 현재 EC2 3대로 운영 중이나, 사용자 증가 혹은 확장으로 인스턴스 수 증가 시 수작업 배포로는 관리 불가능
4. **SSL 인증서 갱신 누락 위험:** 수동 갱신 프로세스는 인증서 만료 위험이 있어 자동화 필요
5. **단일 진입점 장애 위험:** 프론트엔드 서버 장애 시 전체 서비스 접근 불가 (단일 장애점)

### 현황 요약

서비스는 일평균 예상 사용자 최대 150명, 일일 배포 1-2회 수준으로 수작업 배포로도 운영에 큰 문제는 없으나, 배포 시 약 45초간의 서비스 중단과 높은 배포 실패율은 사용자 경험과 개발 생산성에 부정적 영향을 미치고 있습니다. Nginx를 활용한 단일 진입점 아키텍처는 현재 규모에서 비용 대비 효율적이지만, 트래픽 증가 시 AWS ALB나 Cloudflare 같은 관리형 서비스로의 전환을 고려해야 합니다.

---

##  플로우차트 (예시)

```mermaid
graph TD
A[개발 완료] --> B[EC2 SSH 접속]
B --> C[SCP로 소스코드 전송]
C --> D[Build & 실행]
D --> E[포트 오픈 확인]
E --> F[로그 확인 및 점검]
F --> G[Nginx 설정 갱신]
G --> H[배포 완료]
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
| SSL 관리 | 수동 갱신 필요 | 자동 갱신 가능 |

---

## 📋 배포 절차 설명서

### 담당자 역할 및 책임

| 역할 | 담당자 | 주요 책임 | 필요 권한 |
|------|--------|---------|----------|
| 배포 책임자 | 클라우드 엔지니어 | 전체 배포 프로세스 조율, 최종 승인 | 모든 EC2 SSH 접근, AWS 콘솔 |
| 프론트엔드 배포 | 프론트엔드 개발자 | EC2-1 배포, 프론트엔드 코드 빌드 및 실행 | EC2-1 SSH 접근 |
| 백엔드 배포 | 백엔드 개발자 | EC2-2 배포, 백엔드 코드 빌드 및 실행, DB 관리 | EC2-2 SSH 접근 |
| AI 서버 배포 | AI 개발자 | EC2-3 배포, AI 모델 및 서버 코드 실행 | EC2-3 SSH 접근 |

### 배포 일정 및 소요 시간

| 단계 | 구체적 작업 내용 | 예상 소요 시간 | 담당자 |
|------|----------------|--------------|--------|
| 배포 공지 | 팀 채널에 배포 일정 및 내용 안내 | 5분 | 클라우드 엔지니어 |
| DB 백업 | PostgreSQL 데이터 덤프 생성 및 백업 저장 | 5분 | 백엔드 개발자 |
| 코드 빌드 준비 | 코드 패키징 및 환경변수 설정 확인 | 5분 | 모든 개발자 |
| 각 서버 배포 | 3개 EC2에 병렬로 코드 전송 및 빌드 수행 | 10분 | 각 담당 개발자 |
| 서비스 재시작 | 각 서버 프로세스 재시작 및 구동 확인 | 5분 | 각 담당 개발자 |
| 배포 검증 | 주요 기능 테스트 및 모니터링 | 10분 | 모든 개발자 |
| **총 소요 시간** | **전체 배포 프로세스 (병렬 작업 포함)** | **약 20-25분** | - |

### 상세 배포 절차

#### 1. 배포 전 준비 (배포 당일 오전 9:30)

- 명령어를 자신의 환경에 맞게 수정해서 사용하세요.

1. 클라우드 담당자는 디스코드 채널에 배포 시작 공지
2. 백엔드, ai 개발자는 PostgreSQL 백업 실행
   ```bash
   # EC2-2 서버에서 실행
   pg_dump -U backend_user -d backend_db -f /tmp/backup_$(date +%Y%m%d).sql
   
   # 백업 파일을 로컬 개발 환경으로 다운로드
   scp -i ~/.ssh/my-key.pem ubuntu@{EC2-2-IP}:/tmp/backup_$(date +%Y%m%d).sql ./backups/
   
   # AWS S3에 백업 파일 업로드 (장기 보관용)
   aws s3 cp /tmp/backup_$(date +%Y%m%d).sql s3://mycompany-db-backups/
   ```
3. 백엔드, ai 개발자는 데이터베이스 스키마 변경 사항 검토
   ```bash
   # 스키마 변경이 필요한 경우 마이그레이션 스크립트 준비
   cat > /tmp/migration_$(date +%Y%m%d).sql << EOF
   -- 스키마 변경 SQL 구문
   ALTER TABLE users ADD COLUMN last_login TIMESTAMP;
   -- 기타 변경 사항
   EOF
   ```
4. 각 개발자는 자신의 코드 최종 점검 및 패키징

#### 2. 프론트엔드 배포

| 단계 | 명령어/작업 | 담당자 | 소요 시간 |
|------|------------|--------|----------|
| SSH 접속 | `ssh -i ~/.ssh/my-key.pem ubuntu@{EC2-1-IP}` | 프론트엔드 개발자 | 1분 |
| 기존 프로세스 종료 | `ps -ef \| grep node \| grep -v grep \| awk '{print $2}' \| xargs kill -9` | 프론트엔드 개발자 | 1분 |
| 코드 전송 | `scp -r -i ~/.ssh/my-key.pem ./frontend/ ubuntu@{EC2-1-IP}:~/frontend/` | 프론트엔드 개발자 | 2분 |
| 환경변수 설정 | `cp .env.production .env.local` | 프론트엔드 개발자 | 1분 |
| 빌드 및 실행 | `cd ~/frontend && npm install && npm run build && nohup npm run start > frontend.log 2>&1 &` | 프론트엔드 개발자 | 3분 |
| **다운타임** | - | - | **약 5분** |

#### 3. 백엔드 배포

| 단계 | 명령어/작업 | 담당자 | 소요 시간 |
|------|------------|--------|----------|
| SSH 접속 | `ssh -i ~/.ssh/my-key.pem ubuntu@{EC2-2-IP}` | 백엔드 개발자 | 1분 |
| DB 서비스 확인 | `sudo systemctl status postgresql` | 백엔드 개발자 | 1분 |
| DB 마이그레이션 실행 | `psql -U backend_user -d backend_db -f /tmp/migration_$(date +%Y%m%d).sql` | 백엔드 개발자 | 2분 |
| 기존 프로세스 종료 | `ps -ef \| grep java \| grep -v grep \| awk '{print $2}' \| xargs kill -15` | 백엔드 개발자 | 1분 |
| 코드 전송 | `scp -r -i ~/.ssh/my-key.pem ./backend/ ubuntu@{EC2-2-IP}:~/backend/` | 백엔드 개발자 | 2분 |
| 빌드 | `cd ~/backend && ./gradlew clean build` | 백엔드 개발자 | 2-3분 |
| 실행 | `nohup java -jar build/libs/myapp.jar --spring.profiles.active=prod > backend.log 2>&1 &` | 백엔드 개발자 | 1분 |
| DB 연결 확인 | `tail -f backend.log | grep "Database connection"` | 백엔드 개발자 | 1분 |
| **다운타임** | - | - | **약 45초** |

#### 4. AI 서버 배포

| 단계 | 명령어/작업 | 담당자 | 소요 시간 |
|------|------------|--------|----------|
| SSH 접속 | `ssh -i ~/.ssh/my-key.pem ubuntu@{EC2-3-IP}` | AI 개발자 | 1분 |
| DB 서비스 확인 | `sudo systemctl status postgresql` | AI 개발자 | 1분 |
| DB 마이그레이션 실행 | `psql -U ai_user -d ai_db -f /tmp/ai_migration_$(date +%Y%m%d).sql` | AI 개발자 | 2분 |
| 기존 프로세스 종료 | `ps -ef \| grep python \| grep -v grep \| awk '{print $2}' \| xargs kill -15` | AI 개발자 | 1분 |
| 코드 전송 | `scp -r -i ~/.ssh/my-key.pem ./ai/ ubuntu@{EC2-3-IP}:~/ai/` | AI 개발자 | 1-2분 |
| 의존성 설치 | `cd ~/ai && pip install -r requirements.txt` | AI 개발자 | 1-2분 |
| 실행 | `nohup python3 app.py > ai.log 2>&1 &` | AI 개발자 | 1분 |
| DB 연결 확인 | `tail -f ai.log | grep "Database"` | AI 개발자 | 1분 |
| **다운타임** | - | - | **약 30초** |

#### 5. 배포 검증

| 검증 항목 | 방법 | 담당자 | 소요 시간 |
|----------|------|--------|----------|
| 프론트엔드 접속 | 웹브라우저로 서비스 URL 접속 | 클라우드 엔지니어 | 1분 |
| 백엔드 API 테스트 | 주요 API 엔드포인트 호출 테스트 | 백엔드 개발자 | 3분 |
| DB 연결 확인 | 백엔드 로그 확인, 간단한 CRUD 테스트 | 백엔드 개발자 | 2분 |
| AI 기능 테스트 | AI 추론 API 호출 테스트 | AI 개발자 | 3분 |
| 통합 기능 테스트 | E2E 테스트 시나리오 실행 | 클라우드 엔지니어 | 5분 |

#### 6. 롤백 계획 (문제 발생 시)

| 단계 | 명령어/작업 | 담당자 | 소요 시간 |
|------|------------|--------|----------|
| 문제 발견 시 보고 | 디스코드 채널에 문제 내용 공유 | 문제 발견자 | 즉시 |
| 백엔드 DB 백업 복구 준비 | `scp -i ~/.ssh/my-key.pem ./backups/backend_backup_$(date +%Y%m%d).sql ubuntu@{EC2-2-IP}:/tmp/` | 백엔드 개발자 | 2분 |
| AI DB 백업 복구 준비 | `scp -i ~/.ssh/my-key.pem ./backups/ai_backup_$(date +%Y%m%d).sql ubuntu@{EC2-3-IP}:/tmp/` | AI 개발자 | 2분 |
| 백엔드 DB 복구 | `psql -U backend_user -d backend_db -f /tmp/backend_backup_$(date +%Y%m%d).sql` | 백엔드 개발자 | 5분 |
| AI DB 복구 | `psql -U ai_user -d ai_db -f /tmp/ai_backup_$(date +%Y%m%d).sql` | AI 개발자 | 5분 |
| 이전 버전 재배포 | 각 서버별 이전 버전 재배포 | 각 담당 개발자 | 15-20분 |

#### 7. 데이터베이스 관리 상세 절차

##### 7.1 정기 백업 계획
- **일일 백업**: 매일 새벽 3시 자동화된 스크립트로 DB 덤프 생성
  ```bash
  # EC2-2 서버 (/etc/cron.d/db-backup 파일에 추가)
  0 3 * * * ubuntu pg_dump -U backend_user -d backend_db -f /backups/backend/daily/backup_$(date +\%Y\%m\%d).sql
  
  # EC2-3 서버 (/etc/cron.d/db-backup 파일에 추가)
  0 3 * * * ubuntu pg_dump -U ai_user -d ai_db -f /backups/ai/daily/backup_$(date +\%Y\%m\%d).sql
  ```
- **주간 백업**: 매주 일요일 S3로 백업 파일 전송
  ```bash
  # EC2-2 서버 (/etc/cron.d/db-backup 파일에 추가)
  0 4 * * 0 ubuntu aws s3 sync /backups/backend/daily/ s3://mycompany-db-backups/backend/weekly/
  
  # EC2-3 서버 (/etc/cron.d/db-backup 파일에 추가)
  0 4 * * 0 ubuntu aws s3 sync /backups/ai/daily/ s3://mycompany-db-backups/ai/weekly/
  ```

##### 7.2 EC2 재시작 후 데이터베이스 복구 절차
1. EC2 인스턴스가 재시작된 경우
   ```bash
   # PostgreSQL 서비스 상태 확인
   sudo systemctl status postgresql
   
   # 서비스가 중지된 경우 시작
   sudo systemctl start postgresql
   
   # 데이터베이스 연결 확인
   sudo -u postgres psql -c "\l"
   ```

2. 데이터베이스 손상이 발생한 경우
   ```bash
   # 손상된 DB 삭제
   sudo -u postgres psql -c "DROP DATABASE IF EXISTS mydb;"
   
   # 새 DB 생성
   sudo -u postgres psql -c "CREATE DATABASE mydb;"
   
   # 최근 백업에서 복구
   sudo -u postgres psql -d mydb -f /backups/daily/backup_$(ls -t /backups/daily/ | head -1)
   ```

3. 백업 파일이 손상된 경우
   ```bash
   # S3에서 백업 파일 복원
   aws s3 cp s3://mycompany-db-backups/weekly/backup_YYYYMMDD.sql /tmp/
   
   # 복원된 파일로 데이터베이스 복구
   sudo -u postgres psql -d mydb -f /tmp/backup_YYYYMMDD.sql
   ```

##### 7.3 데이터베이스 마이그레이션 관리
- 모든 스키마 변경은 버전 관리되는 SQL 스크립트로 문서화
- 마이그레이션 실행 전후 스키마 검증 필수
  ```bash
  # 마이그레이션 전 스키마 덤프
  pg_dump -U myuser -d mydb --schema-only > /tmp/schema_before.sql
  
  # 마이그레이션 실행
  psql -U myuser -d mydb -f migration_script.sql
  
  # 마이그레이션 후 스키마 덤프 및 비교
  pg_dump -U myuser -d mydb --schema-only > /tmp/schema_after.sql
  diff /tmp/schema_before.sql /tmp/schema_after.sql
  ```

---