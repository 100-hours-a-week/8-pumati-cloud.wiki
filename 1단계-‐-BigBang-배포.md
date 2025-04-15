# Next.js 프론트엔드 수작업 배포 가이드 (Docker 미사용)

## 1. 아키텍처 구성

- 배포 대상: AWS EC2 (Ubuntu 20.04)
- 프레임워크: Next.js
- 실행 구조: `npm run build` → `npm start`
- 프록시: Nginx로 외부 트래픽 포워딩
- 백그라운드 실행: `pm2` 또는 `systemd`
- 모니터링 도구: `Node Exporter + Prometheus + Grafana`

---

## 2. 사전 설치 및 기본 구성

### 2.1 Node.js 설치

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
2.2 Nginx 설치
bash
복사
편집
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
3. 프로젝트 배포 절차
3.1 프로젝트 복제 및 이동
bash
복사
편집
ssh -i ~/.ssh/my-key.pem ubuntu@<EC2-IP>
git clone https://github.com/your-org/frontend.git
cd frontend
3.2 환경 변수 설정
bash
복사
편집
cp .env.production .env.local
.env.local은 Next.js 실행 시 자동으로 불러옴

3.3 의존성 설치 및 빌드
bash
복사
편집
npm install
npm run build
4. 프론트 실행 방식
옵션 A. pm2로 실행
bash
복사
편집
npm install -g pm2
pm2 start npm --name "nextjs-app" -- start
pm2 save
pm2 startup
옵션 B. systemd 서비스 등록
bash
복사
편집
sudo nano /etc/systemd/system/nextjs.service
ini
복사
편집
[Unit]
Description=Next.js App
After=network.target

[Service]
WorkingDirectory=/home/ubuntu/frontend
ExecStart=/usr/bin/npm start
Restart=always
User=ubuntu
Environment=NODE_ENV=production
Environment=PORT=3000

[Install]
WantedBy=multi-user.target
bash
복사
편집
sudo systemctl daemon-reexec
sudo systemctl enable nextjs
sudo systemctl start nextjs
5. Nginx 리버스 프록시 설정
5.1 서버 설정
bash
복사
편집
sudo nano /etc/nginx/sites-available/nextjs
nginx
복사
편집
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
bash
복사
편집
sudo ln -s /etc/nginx/sites-available/nextjs /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
6. 포트 및 실행 상태 확인
bash
복사
편집
netstat -tulnp | grep 3000
curl http://localhost:3000
7. 로그 확인
pm2 로그
bash
복사
편집
pm2 logs nextjs-app
systemd 로그
bash
복사
편집
journalctl -u nextjs -f
Nginx 로그
bash
복사
편집
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log
8. 모니터링 도구 구성 (선택)
8.1 Node Exporter 설치
bash
복사
편집
wget https://github.com/prometheus/node_exporter/releases/download/v1.6.1/node_exporter-1.6.1.linux-amd64.tar.gz
tar xvfz node_exporter-1.6.1.linux-amd64.tar.gz
sudo cp node_exporter-1.6.1.linux-amd64/node_exporter /usr/local/bin/
bash
복사
편집
sudo useradd -rs /bin/false node_exporter
bash
복사
편집
sudo nano /etc/systemd/system/node_exporter.service
ini
복사
편집
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=default.target
bash
복사
편집
sudo systemctl daemon-reexec
sudo systemctl enable node_exporter
sudo systemctl start node_exporter
8.2 Prometheus 서버에서 타깃 추가
yaml
복사
편집
- job_name: 'frontend-node'
  static_configs:
    - targets: ['<frontend-ip>:9100']
8.3 Grafana에서 Prometheus 연동 후 대시보드 구성
Import Dashboard ID: 1860 (Node Exporter Full)

CPU, Memory, Network 사용률 실시간 시각화

9. 배포 체크리스트
 Git Pull 완료

 .env.local 적용 확인

 npm run build 성공

 포트 오픈 상태 확인 (3000)

 Nginx 설정 정상 (nginx -t)

 외부에서 접속 가능 (curl, 브라우저)

 로그에 에러 없음

 Node Exporter /metrics 응답 확인 (curl localhost:9100/metrics)

10. 참고사항
next export를 사용할 경우 정적 파일만 배포할 수 있지만 SSR 기능은 사용 불가

프로덕션 환경에서는 NODE_ENV=production을 명시해야 최적화된 빌드 적용

추후 자동화를 위해 CI/CD 도입 시 build → S3 → CloudFront로 전환 고려 가능