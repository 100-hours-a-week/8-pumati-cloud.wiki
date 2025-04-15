# 2단계: CI(지속적 통합) 파이프라인 구축 설계

---

## ✅ 1. 개요

2단계에서는 수작업 배포(Big Bang)의 한계를 극복하고,  
팀 단위 협업 환경에서 안정적이고 반복 가능한 **코드 통합(CI, Continuous Integration)** 체계를 구축합니다.  
이를 위해 Git, GitHub를 도입하고, CI 도구로 Jenkins를 선택하여 **자동화된 빌드, 테스트, 산출물 관리 파이프라인**을 구성합니다.

프로젝트는 **프론트엔드(Next.js), 백엔드(Spring Boot), AI 서버(FastAPI)** 세 개의 독립적인 레포지토리로 분리하여 관리하고, 각 레포지토리마다 별도의 CI 파이프라인을 구성합니다.

---

## ✅ 2. 도입 배경

### 🔹 Git & GitHub 도입 이유

| 필요성 | 설명 |
|--------|------|
| **버전 관리** | 개발 변경 사항을 이력으로 남기고, 커밋 단위로 추적 가능 |
| **협업 병합 관리** | 병합 전 Pull Request 기반 코드 리뷰 및 테스트 가능 |
| **롤백 기반 확보** | 오류 발생 시 안정된 커밋 기준으로 되돌릴 수 있음 |
| **CI 도구 연동** | Jenkins와의 연동으로 빌드 트리거 및 상태 확인 가능 |

### 🔹 CI 도입 이유

| 문제점 (1단계에서 경험) | CI 도입 기대 효과 |
|-------------------------|---------------------|
| 수동 빌드/배포 반복 | 자동화된 빌드와 테스트 |
| 테스트 누락, 실수 잦음 | 커밋 시 자동 검증 |
| 배포 기록 없음 | 빌드 로그, 실패 시 알림 |
| 빌드 환경 불일치 | 동일한 빌드 환경 확보 |

### 🔹 레포지토리 분리 이유

| 분리 전 | 분리 후 |
|---------|---------|
| 모노레포로 인한 무거운 체크아웃 | 각 파트별 독립적인 체크아웃과 빌드 |
| 모든 컴포넌트가 동시에 빌드됨 | 변경된 컴포넌트만 빌드 가능 |
| 하나의 CI 파이프라인 유지 | 각 컴포넌트에 최적화된 CI 파이프라인 |
| 전체 테스트 수행으로 CI 시간 길어짐 | 필요한 테스트만 수행하여 CI 시간 단축 |

---

## ✅ 3. Jenkins 도입 이유

### Jenkins만의 강점 (vs GitHub Actions)

| 항목 | Jenkins | GitHub Actions |
|------|---------|----------------|
| **실행 환경 통제** | EC2 위에 직접 설치, 모든 리소스 내가 설정 | GitHub runner에서 제한된 자원 |
| **고급 스크립트 구성** | `Jenkinsfile` (Groovy) 기반 조건 분기, 병렬 실행 가능 | YAML 기반으로 구조는 단순하지만 유연성 낮음 |
| **플러그인 생태계** | Slack, Discord, Docker, Helm, ArgoCD 등 1800개 이상 | Actions Marketplace 기반이나 기능은 제한적 |
| **확장성/유연성** | Helm, Kubernetes, ArgoCD 연계에 강력 | 가능은 하지만 통합 과정 제약 있음 |

> GitHub Actions도 충분히 검토했으나(추가적인 컴퓨팅 리소스 사용이 필요없다는 점이 최대 강점),  
> **장기적으로 Kubernetes, Helm, ArgoCD와의 고도화된 연계를 고려한 CI 구조 설계**가 필요했고,  
> Jenkins의 높은 커스터마이징과 유연성은 이후의 **CD 및 모니터링 파이프라인 확장성** 측면에서 강점으로 작용한다고 판단했습니다.

---

## ✅ 4. CI 파이프라인 설계

### 📌 브랜치 전략

본 프로젝트에서는 단순하면서도 효과적인 브랜치 전략을 적용합니다:

| 브랜치 | 설명 | CI 동작 |
|--------|------|---------|
| `dev` | 개발 환경 브랜치, 기능 개발이 완료된 코드 통합 | 기본 빌드, 모든 테스트 실행, 개발 환경 설정 사용 |
| `main` | 프로덕션 환경 브랜치, 배포 가능한 안정적인 코드 | 모든 빌드 및 테스트, 추가 보안 검사, 프로덕션 환경 설정 사용 |

### 📌 트리거 전략

| 이벤트 | 동작 |
|--------|------|
| `dev` 브랜치 푸시 | 개발용 빌드 + 테스트 수행 |
| `main` 브랜치 푸시 | 프로덕션용 빌드 + 테스트 + 보안 검사 수행 |
| Pull Request 생성 시 | 병합 대상 브랜치 환경으로 테스트 |
| 주간 빌드 | 매주 일요일 새벽 자동 빌드 및 테스트 검증 |

### 📦 레포지토리별 파이프라인 단계

#### 프론트엔드 (Next.js)

| 단계 | 작업 내용 | 도구 |
|------|-----------|------|
| Checkout | GitHub에서 코드 가져오기 | Git |
| Dependency Install | 의존성 설치 | npm/yarn |
| Lint | ESLint, Prettier | ESLint |
| Unit Test | Jest, React Testing Library | Jest |
| Build | 환경별 빌드 | Next.js |
| Artifact 저장 | 빌드 산출물 S3 전송 | AWS CLI |
| 알림 | Discord Webhook | Discord API |

#### 백엔드 (Spring Boot)

| 단계 | 작업 내용 | 도구 |
|------|-----------|------|
| Checkout | GitHub에서 코드 가져오기 | Git |
| 정적 분석 | SpotBugs, CheckStyle | Gradle 플러그인 |
| Unit Test | JUnit | JUnit |
| Integration Test | 통합 테스트 | JUnit |
| Build | Gradle 빌드 | Gradle |
| 보안 검사 | OWASP Dependency Check | OWASP |
| Artifact 저장 | JAR 파일 S3 전송 | AWS CLI |
| 알림 | Discord Webhook | Discord API |

#### AI 서버 (FastAPI)

| 단계 | 작업 내용 | 도구 |
|------|-----------|------|
| Checkout | GitHub에서 코드 가져오기 | Git |
| 의존성 설치 | Python 패키지 설치 | pip |
| Lint | Flake8, Black | Flake8 |
| Unit Test | pytest | pytest |
| Build | Docker 이미지 빌드 | Docker |
| 보안 검사 | Safety | Safety |
| Artifact 저장 | Docker 이미지 저장 | Docker Registry |
| 알림 | Discord Webhook | Discord API |

---

## ✅ 5. Jenkinsfile 구조 예시

### 5.1 프론트엔드 Jenkinsfile

```groovy
pipeline {
  agent any
  
  triggers {
    // dev 또는 main 브랜치 푸시 시 트리거
    githubPush(
      branches: ['dev', 'main']
    )
    // Pull Request 생성 시 트리거
    githubPullRequests()
    // 주간 빌드 (매주 일요일 새벽 2시)
    cron('0 2 * * 0')
  }

  environment {
    DISCORD_WEBHOOK = credentials('discord-webhook-url')
    NODE_VERSION = '16'
    NPM_CONFIG_CACHE = '.npm'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('환경 설정') {
      steps {
        script {
          // 브랜치에 따라 환경 변수 설정
          if (env.BRANCH_NAME == 'main') {
            env.NODE_ENV = 'production'
            env.CONFIG_ENV = 'production'
            echo '프로덕션 환경으로 설정합니다.'
          } else {
            env.NODE_ENV = 'development'
            env.CONFIG_ENV = 'development'
            echo '개발 환경으로 설정합니다.'
          }
        }
      }
    }

    stage('의존성 설치') {
      steps {
        sh 'npm ci'
      }
    }

    stage('Lint') {
      steps {
        sh 'npm run lint'
      }
    }

    stage('테스트') {
      steps {
        sh 'npm test -- --coverage'
      }
      post {
        always {
          junit 'junit.xml'
          publishHTML([
            allowMissing: false,
            alwaysLinkToLastBuild: true,
            keepAll: true,
            reportDir: 'coverage',
            reportFiles: 'index.html',
            reportName: 'Coverage Report'
          ])
        }
      }
    }

    stage('빌드') {
      steps {
        // 환경별 설정 파일 복사
        sh "cp .env.${env.CONFIG_ENV} .env.local"
        sh 'npm run build'
      }
    }

    stage('산출물 저장') {
      when {
        anyOf {
          branch 'dev'
          branch 'main'
        }
      }
      steps {
        sh "aws s3 sync out/ s3://my-frontend-artifacts/builds/${env.BRANCH_NAME}/${BUILD_NUMBER}/"
      }
    }
  }

  post {
    success {
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"✅ 프론트엔드(${env.BRANCH_NAME}) CI 빌드 성공!\"}' ${DISCORD_WEBHOOK}"
    }
    failure {
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"❌ 프론트엔드(${env.BRANCH_NAME}) CI 빌드 실패! 확인이 필요합니다.\"}' ${DISCORD_WEBHOOK}"
    }
    always {
      cleanWs()
    }
  }
}
```

### 5.2 백엔드 Jenkinsfile

```groovy
pipeline {
  agent any
  
  triggers {
    githubPush(
      branches: ['dev', 'main']
    )
    githubPullRequests()
    cron('0 2 * * 0')
  }

  environment {
    DISCORD_WEBHOOK = credentials('discord-webhook-url')
    JAVA_HOME = tool 'JDK17'
    PATH = "${env.JAVA_HOME}/bin:${env.PATH}"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('환경 설정') {
      steps {
        script {
          if (env.BRANCH_NAME == 'main') {
            env.SPRING_PROFILES_ACTIVE = 'production'
            echo '프로덕션 환경으로 설정합니다.'
          } else {
            env.SPRING_PROFILES_ACTIVE = 'development'
            echo '개발 환경으로 설정합니다.'
          }
        }
      }
    }

    stage('정적 분석') {
      steps {
        sh './gradlew checkstyleMain spotbugsMain'
      }
      post {
        always {
          recordIssues(
            tools: [
              checkStyle(pattern: '**/build/reports/checkstyle/*.xml'),
              spotBugs(pattern: '**/build/reports/spotbugs/*.xml')
            ]
          )
        }
      }
    }

    stage('테스트') {
      parallel {
        stage('단위 테스트') {
          steps {
            sh './gradlew test'
          }
        }
        stage('통합 테스트') {
          when {
            anyOf {
              branch 'dev'
              branch 'main'
            }
          }
          steps {
            sh './gradlew integrationTest'
          }
        }
      }
      post {
        always {
          junit '**/build/test-results/**/*.xml'
          jacoco(
            execPattern: '**/build/jacoco/*.exec',
            classPattern: '**/build/classes/java/main',
            sourcePattern: '**/src/main/java'
          )
        }
      }
    }

    stage('보안 검사') {
      when {
        branch 'main'
      }
      steps {
        sh './gradlew dependencyCheckAnalyze'
      }
      post {
        always {
          publishHTML([
            allowMissing: false,
            alwaysLinkToLastBuild: true,
            keepAll: true,
            reportDir: 'build/reports/dependency-check-report',
            reportFiles: 'dependency-check-report.html',
            reportName: 'Dependency Check Report'
          ])
        }
      }
    }

    stage('빌드') {
      steps {
        sh './gradlew clean build -x test'
      }
    }

    stage('산출물 저장') {
      when {
        anyOf {
          branch 'dev'
          branch 'main'
        }
      }
      steps {
        sh "aws s3 cp build/libs/*.jar s3://my-backend-artifacts/builds/${env.BRANCH_NAME}/${BUILD_NUMBER}/"
      }
    }
  }

  post {
    success {
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"✅ 백엔드(${env.BRANCH_NAME}) CI 빌드 성공!\"}' ${DISCORD_WEBHOOK}"
    }
    failure {
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"❌ 백엔드(${env.BRANCH_NAME}) CI 빌드 실패! 확인이 필요합니다.\"}' ${DISCORD_WEBHOOK}"
    }
    always {
      cleanWs()
    }
  }
}
```

### 5.3 AI 서버 Jenkinsfile

```groovy
pipeline {
  agent any
  
  triggers {
    githubPush(
      branches: ['dev', 'main']
    )
    githubPullRequests()
    cron('0 2 * * 0')
  }

  environment {
    DISCORD_WEBHOOK = credentials('discord-webhook-url')
    PYTHON_VERSION = '3.9'
    DOCKER_REGISTRY = credentials('docker-registry')
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('환경 설정') {
      steps {
        script {
          if (env.BRANCH_NAME == 'main') {
            env.AI_ENV = 'production'
            env.IMAGE_TAG = 'prod'
            echo '프로덕션 환경으로 설정합니다.'
          } else {
            env.AI_ENV = 'development'
            env.IMAGE_TAG = 'dev'
            echo '개발 환경으로 설정합니다.'
          }
        }
        // 환경별 설정 파일 복사
        sh "cp config/${env.AI_ENV}.env .env"
      }
    }

    stage('의존성 설치') {
      steps {
        sh 'pip install -r requirements.txt'
        sh 'pip install -r requirements-dev.txt'
      }
    }

    stage('Lint') {
      steps {
        sh 'flake8 app tests'
        sh 'black --check app tests'
      }
    }

    stage('테스트') {
      steps {
        sh 'pytest tests/ --cov=app --cov-report=xml'
      }
      post {
        always {
          junit 'pytest.xml'
          cobertura coberturaReportFile: 'coverage.xml'
        }
      }
    }

    stage('보안 검사') {
      when {
        branch 'main'
      }
      steps {
        sh 'safety check -r requirements.txt'
      }
    }

    stage('Docker 빌드') {
      when {
        anyOf {
          branch 'dev'
          branch 'main'
        }
      }
      steps {
        sh "docker build -t ai-service:${env.IMAGE_TAG} ."
        sh "docker tag ai-service:${env.IMAGE_TAG} ${DOCKER_REGISTRY}/ai-service:${env.IMAGE_TAG}"
      }
    }

    stage('Docker 푸시') {
      when {
        anyOf {
          branch 'dev'
          branch 'main'
        }
      }
      steps {
        sh 'docker login -u ${DOCKER_REGISTRY_USR} -p ${DOCKER_REGISTRY_PSW}'
        sh "docker push ${DOCKER_REGISTRY}/ai-service:${env.IMAGE_TAG}"
      }
    }
  }

  post {
    success {
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"✅ AI 서버(${env.BRANCH_NAME}) CI 빌드 성공!\"}' ${DISCORD_WEBHOOK}"
    }
    failure {
      sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"❌ AI 서버(${env.BRANCH_NAME}) CI 빌드 실패! 확인이 필요합니다.\"}' ${DISCORD_WEBHOOK}"
    }
    always {
      cleanWs()
    }
  }
}
```

### 5.4 브랜치별 환경 설정 파일 관리

각 레포지토리는 `dev`와 `main` 브랜치에 맞는 환경 설정 파일을 관리합니다:

#### 프론트엔드 환경 설정 파일
```
# .env.development
NEXT_PUBLIC_API_URL=https://api-dev.example.com
NEXT_PUBLIC_AI_API_URL=https://ai-api-dev.example.com

# .env.production
NEXT_PUBLIC_API_URL=https://api.example.com
NEXT_PUBLIC_AI_API_URL=https://ai-api.example.com
```

#### 백엔드 환경 설정 파일
```
# application-development.properties
spring.datasource.url=jdbc:postgresql://dev-db.example.com:5432/myapp
logging.level.root=DEBUG

# application-production.properties
spring.datasource.url=jdbc:postgresql://prod-db.example.com:5432/myapp
logging.level.root=INFO
```

#### AI 서버 환경 설정 파일
```
# config/development.env
DATABASE_URL=postgresql://user:password@dev-db.example.com:5432/ai_db
LOG_LEVEL=DEBUG

# config/production.env
DATABASE_URL=postgresql://user:password@prod-db.example.com:5432/ai_db
LOG_LEVEL=INFO
```

---

## ✅ 6. 제출 항목 정리

### 📌 CI 파이프라인 다이어그램

```mermaid
graph TD
    subgraph "프론트엔드 CI"
    A1[개발자가 GitHub에 Push] --> B1[Jenkins 감지]
    B1 --> C1[Checkout]
    C1 --> D1[환경설정: dev/main]
    D1 --> E1[의존성 설치]
    E1 --> F1[Lint]
    F1 --> G1[테스트]
    G1 --> H1[빌드]
    H1 --> I1[산출물 저장]
    I1 --> J1[Discord 알림]
    end
    
    subgraph "백엔드 CI"
    A2[개발자가 GitHub에 Push] --> B2[Jenkins 감지]
    B2 --> C2[Checkout]
    C2 --> D2[환경설정: dev/main]
    D2 --> E2[정적 분석]
    E2 --> F2[테스트]
    F2 --> G2[빌드]
    G2 --> H2[산출물 저장]
    H2 --> I2[Discord 알림]
    end
    
    subgraph "AI 서버 CI"
    A3[개발자가 GitHub에 Push] --> B3[Jenkins 감지]
    B3 --> C3[Checkout]
    C3 --> D3[환경설정: dev/main]
    D3 --> E3[의존성 설치]
    E3 --> F3[Lint & 테스트]
    F3 --> G3[Docker 빌드]
    G3 --> H3[Docker 푸시]
    H3 --> I3[Discord 알림]
    end
```

---

### 📌 설계 문서 요약

- **다중 레포지토리 전략**: 프론트엔드, 백엔드, AI 서버 각각 독립적으로 관리
- **브랜치 전략**: `dev`(개발), `main`(프로덕션) 두 개의 주요 브랜치 운영
- **환경 분리**: 브랜치별로 개발/프로덕션 환경 설정 자동 적용
- **CI 흐름**: Push → 자동 빌드/테스트 → 품질 검사 → 산출물 보존 → 알림
- **Jenkins 활용**: 각 레포지토리별 최적화된 CI 파이프라인 구성

---

### 📌 설정 및 스크립트 명세

| 레포지토리 | 주요 CI 도구 | 산출물 형태 | 품질 검사 도구 |
|-----------|-------------|------------|--------------|
| 프론트엔드 | npm, Jest | 정적 파일 | ESLint, Prettier |
| 백엔드 | Gradle, JUnit | JAR 파일 | CheckStyle, SpotBugs, Jacoco |
| AI 서버 | pytest, Docker | Docker 이미지 | Flake8, Black, Coverage |

---

## ✅ 추가 자료 (선택)

| 항목 | Before (1단계) | After (2단계) |
|------|----------------|---------------|
| 배포 실수율 | 수작업으로 약 30% 발생 | 빌드/테스트 실패 시 즉시 중단 |
| 배포 기록 | 수기 기록, 불명확 | Git 커밋 + Jenkins 로그 보존 |
| 빌드 일관성 | 개발자마다 환경 달라 문제 발생 | 공통 Jenkins 빌드 환경 통일 |
| 커버리지 확인 | 없음 | 테스트 커버리지 시각화 도입 |
| 분리 배포 | 전체 시스템 한번에 배포 | 컴포넌트별 독립 배포 가능 |

---
