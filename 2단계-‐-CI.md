# 2단계: CI(지속적 통합) 파이프라인 구축 설계

---

## ✅ 1. 개요

2단계에서는 수작업 배포(Big Bang)의 한계를 극복하고,  
팀 단위 협업 환경에서 안정적이고 반복 가능한 **코드 통합(CI, Continuous Integration)** 체계를 구축합니다.  
이를 위해 Git, GitHub를 도입하고, CI 도구로 Jenkins를 선택하여 **자동화된 빌드, 테스트, 산출물 관리 파이프라인**을 구성합니다.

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

---

## ✅ 3. Jenkins 도입 이유

### Jenkins만의 강점 (vs GitHub Actions)

| 항목 | Jenkins | GitHub Actions |
|------|---------|----------------|
| **실행 환경 통제** | EC2 위에 직접 설치, 모든 리소스 내가 설정 | GitHub runner에서 제한된 자원 |
| **고급 스크립트 구성** | `Jenkinsfile` (Groovy) 기반 조건 분기, 병렬 실행 가능 | YAML 기반으로 구조는 단순하지만 유연성 낮음 |
| **플러그인 생태계** | Slack, Discord, Docker, Helm, ArgoCD 등 1800개 이상 | Actions Marketplace 기반이나 기능은 제한적 |
| **확장성/유연성** | Helm, Kubernetes, ArgoCD 연계에 강력 | 가능은 하지만 통합 과정 제약 있음 |
| **사내 인프라 대응** | 설치형 → 폐쇄망, 내부망, EC2 등 모두 가능 | GitHub 플랫폼에 종속됨 |

> GitHub Actions도 충분히 검토했으나(추가적인 컴퓨팅 리소스 사용이 필요없다는 점이 최대 강점),  
> **장기적으로 Kubernetes, Helm, ArgoCD와의 고도화된 연계를 고려한 CI 구조 설계**가 필요했고,  
> Jenkins의 높은 커스터마이징과 유연성은 이후의 **CD 및 모니터링 파이프라인 확장성** 측면에서 강점으로 작용한다고 판단했습니다.

---

## ✅ 4. CI 파이프라인 설계

### 📌 트리거 전략

| 이벤트 | 동작 |
|--------|------|
| `main` 브랜치 푸시 | 자동 빌드 + 테스트 수행 |
| Pull Request 생성 시 | 병합 전 자동 테스트 |
| 주간 빌드 | 매주 일요일 새벽 자동 빌드 및 테스트 검증 |

---

### 📦 파이프라인 단계

| 단계 | 작업 내용 | 도구 |
|------|-----------|------|
| Checkout | GitHub에서 코드 가져오기 | Git |
| Build | 프론트 (`npm build`), 백엔드 (`./gradlew build`) | Node, Gradle |
| Lint | ESLint (JS), SpotBugs (Java) | ESLint, SpotBugs |
| Unit Test | `Jest`, `JUnit` 기반 테스트 실행 | Jest, JUnit |
| Coverage | 커버리지 리포트 생성 | nyc, jacoco |
| Artifact 저장 | 빌드 산출물 zip, S3 전송 | zip, AWS CLI |
| 알림 | Discord Webhook | Discord API |

---

## ✅ 5. Jenkinsfile 구조 예시

### 5.1 기본 구조 및 핵심 컴포넌트

```groovy
pipeline {
  agent any  // 어떤 Jenkins 에이전트에서도 실행 가능

  environment {
    NODE_ENV = 'production'  // 환경 변수 설정 - 프로덕션 모드로 빌드
    DISCORD_WEBHOOK = credentials('discord-webhook-url')  // Jenkins 자격 증명에서 웹훅 URL 가져오기
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm  // 소스 코드 관리 시스템에서 코드 체크아웃
      }
    }

    stage('Frontend Build') {
      steps {
        dir('frontend') {  // 'frontend' 디렉토리 내에서 명령 실행
          sh 'npm install'  // 종속성 설치
          sh 'npm run build'  // 프론트엔드 빌드
        }
      }
    }

    stage('Backend Build') {
      steps {
        dir('backend') {  // 'backend' 디렉토리 내에서 명령 실행
          sh './gradlew clean build'  // Gradle을 사용하여 백엔드 빌드
        }
      }
    }

    stage('AI Test') {
      steps {
        dir('ai') {  // 'ai' 디렉토리 내에서 명령 실행
          sh 'pip install -r requirements.txt'  // Python 종속성 설치
          sh 'pytest tests/'  // 테스트 실행
        }
      }
    }

    stage('Artifact') {
      steps {
        sh 'zip -r backend.zip backend/build/libs/'  // 백엔드 빌드 결과물 압축
        sh 'aws s3 cp backend.zip s3://my-artifacts/ci-builds/'  // S3에 업로드
      }
    }

    stage('Notify') {
      steps {
        sh 'curl -X POST -H "Content-Type: application/json" -d \'{"content":"✅ CI 빌드 성공!"}\' ${DISCORD_WEBHOOK}'  // Discord에 알림
      }
    }
  }

  post {
    success {
      echo '✅ 빌드 성공 - 모든 단계가 성공적으로 완료되었습니다'
    }
    failure {
      echo '❌ 빌드 실패 - 실패한 단계를 확인하세요'
      sh 'curl -X POST -H "Content-Type: application/json" -d \'{"content":"❌ CI 빌드 실패! 확인이 필요합니다."}\' ${DISCORD_WEBHOOK}'
    }
    always {
      // 항상 실행되는 코드 블록 (정리 작업 등)
      cleanWs()  // 작업 공간 정리
    }
  }
}
```

### 5.2 고급 Jenkinsfile 패턴 적용

#### 5.2.1 병렬 처리

프론트엔드와 백엔드 빌드를 병렬로 실행하여 CI 시간을 단축할 수 있습니다:

```groovy
stage('Parallel Builds') {
  parallel {
    stage('Frontend') {
      steps {
        dir('frontend') {
          sh 'npm install && npm run build'
        }
      }
    }
    stage('Backend') {
      steps {
        dir('backend') {
          sh './gradlew clean build'
        }
      }
    }
  }
}
```

#### 5.2.2 조건부 실행

특정 조건에서만 스테이지를 실행할 수 있습니다:

```groovy
stage('Deploy to Staging') {
  when {
    branch 'develop'  // develop 브랜치일 때만 실행
  }
  steps {
    echo 'Staging 환경에 배포합니다.'
    // 배포 명령어
  }
}

stage('Deploy to Production') {
  when {
    branch 'main'  // main 브랜치일 때만 실행
  }
  steps {
    echo 'Production 환경에 배포합니다.'
    // 배포 명령어
  }
}
```

#### 5.2.2.1 브랜치 기반 환경별 CI 구성

개발(dev)과 운영(prod) 환경을 브랜치에 따라 구분하고 각 환경에 맞는 CI 파이프라인을 구성하는 방법입니다:

```groovy
pipeline {
  agent any
  
  // 공통 환경 변수 설정
  environment {
    GIT_BRANCH = "${env.BRANCH_NAME}"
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
          // 브랜치에 따라 환경 변수 동적 설정
          if (env.BRANCH_NAME == 'main' || env.BRANCH_NAME == 'master') {
            env.DEPLOYMENT_ENV = 'production'
            env.API_URL = 'https://api.example.com/prod'
            env.DB_HOST = 'prod-db.example.com'
            echo '프로덕션 환경으로 설정합니다.'
          } else if (env.BRANCH_NAME == 'develop') {
            env.DEPLOYMENT_ENV = 'staging'
            env.API_URL = 'https://api.example.com/stage'
            env.DB_HOST = 'stage-db.example.com'
            echo '스테이징 환경으로 설정합니다.'
          } else {
            env.DEPLOYMENT_ENV = 'development'
            env.API_URL = 'https://api.example.com/dev'
            env.DB_HOST = 'dev-db.example.com'
            echo '개발 환경으로 설정합니다.'
          }
        }
      }
    }
    
    stage('프론트엔드 빌드') {
      steps {
        dir('frontend') {
          // 환경에 따른 다른 env 파일 사용
          sh "cp .env.${env.DEPLOYMENT_ENV} .env"
          sh 'npm install'
          sh 'npm run build'
        }
      }
    }
    
    stage('백엔드 빌드') {
      steps {
        dir('backend') {
          // 환경에 따른 다른 properties 파일 사용
          sh "cp src/main/resources/application-${env.DEPLOYMENT_ENV}.properties src/main/resources/application.properties"
          sh './gradlew clean build'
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
            not {
              branch 'feature/*'  // feature 브랜치에서는 통합 테스트 생략
            }
          }
          steps {
            sh './gradlew integrationTest'
          }
        }
      }
    }
    
    stage('보안 검사') {
      when {
        expression { return env.BRANCH_NAME == 'develop' || env.BRANCH_NAME == 'main' }
      }
      steps {
        sh 'npm audit'
        sh './gradlew dependencyCheckAnalyze'
      }
    }
    
    stage('산출물 생성') {
      steps {
        // 환경 식별자를 포함한 아티팩트 이름 생성
        sh "zip -r backend-${env.DEPLOYMENT_ENV}.zip backend/build/libs/"
        sh "aws s3 cp backend-${env.DEPLOYMENT_ENV}.zip s3://my-artifacts/ci-builds/"
      }
    }
    
    stage('배포 준비') {
      when {
        anyOf {
          branch 'develop'
          branch 'main'
        }
      }
      steps {
        echo "${env.DEPLOYMENT_ENV} 환경 배포를 준비합니다."
      }
    }
  }
  
  post {
    success {
      script {
        def message = "${env.DEPLOYMENT_ENV} 환경용 CI 빌드가 성공했습니다!"
        sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"✅ ${message}\"}' ${DISCORD_WEBHOOK}"
      }
    }
    failure {
      script {
        def message = "${env.DEPLOYMENT_ENV} 환경용 CI 빌드가 실패했습니다!"
        sh "curl -X POST -H 'Content-Type: application/json' -d '{\"content\":\"❌ ${message}\"}' ${DISCORD_WEBHOOK}"
      }
    }
  }
}
```

#### 5.2.2.2 브랜치별 환경 설정 파일 관리

각 환경에 대한 설정 파일을 관리하는 방법:

1. **프론트엔드 환경 설정**:
   ```
   # .env.development
   REACT_APP_API_URL=http://localhost:8080/api
   REACT_APP_ENV=development
   
   # .env.staging
   REACT_APP_API_URL=https://stage-api.example.com
   REACT_APP_ENV=staging
   
   # .env.production
   REACT_APP_API_URL=https://api.example.com
   REACT_APP_ENV=production
   ```

2. **백엔드 환경 설정**:
   ```
   # application-development.properties
   spring.datasource.url=jdbc:mysql://localhost:3306/myapp
   spring.profiles.active=development
   
   # application-staging.properties
   spring.datasource.url=jdbc:mysql://stage-db.example.com:3306/myapp
   spring.profiles.active=staging
   
   # application-production.properties
   spring.datasource.url=jdbc:mysql://prod-db.example.com:3306/myapp
   spring.profiles.active=production
   ```

#### 5.2.2.3 브랜치별 CI 전략 모범 사례

| 브랜치 | 수행할 CI 작업 | 특징 |
|--------|---------------|------|
| `feature/*` | 기본 빌드, 단위 테스트 | 가볍고 빠른 CI로 개발 속도 유지 |
| `develop` | 모든 테스트, 코드 품질, 보안 검사 | 개발 완료된 코드의 통합 검증 |
| `release/*` | 모든 테스트 + 성능 테스트 | 출시 준비 최종 검증 |
| `main`/`master` | 모든 테스트 + 보안 검사 | 프로덕션 품질 보장 |

**추가 팁**:
1. 브랜치별 CI 작업은 GitHub webhook과 Jenkins의 Multibranch Pipeline을 활용하면 자동으로 각 브랜치별 파이프라인을 생성할 수 있습니다.
2. 환경변수는 Jenkins Credentials Plugin을 통해 민감한 정보를 안전하게 관리하는 것이 좋습니다.
3. 브랜치 전략(GitFlow, GitHub Flow 등)과 CI 전략을 함께 설계하면 더 효과적입니다.

#### 5.2.3 테스트 결과 수집 및 게시

JUnit 및 코드 커버리지 결과를 수집하고 표시합니다:

```groovy
stage('Test & Coverage') {
  steps {
    dir('backend') {
      sh './gradlew test jacocoTestReport'
    }
  }
  post {
    always {
      junit 'backend/build/test-results/**/*.xml'  // JUnit 결과 수집
      jacoco(  // 코드 커버리지 결과 수집
        execPattern: 'backend/build/jacoco/test.exec',
        classPattern: 'backend/build/classes',
        sourcePattern: 'backend/src/main/java',
        exclusionPattern: 'backend/src/test/*'
      )
    }
  }
}
```

#### 5.2.4 타임아웃 및 재시도 메커니즘

빌드/테스트 단계가 너무 오래 걸리거나 일시적인 네트워크 문제로 실패할 경우를 대비합니다:

```groovy
stage('Integration Tests') {
  options {
    timeout(time: 30, unit: 'MINUTES')  // 30분 이상 걸리면 중단
    retry(3)  // 실패 시 최대 3번 재시도
  }
  steps {
    sh './run-integration-tests.sh'
  }
}
```

### 5.3 Jenkinsfile의 주요 장점 및 구현 포인트

1. **선언적 파이프라인 구문** - `pipeline` 블록은 Jenkins 파이프라인의 선언적 구문으로, 가독성이 높고 직관적입니다.

2. **전체 빌드 라이프사이클 관리** - 코드 체크아웃부터 빌드, 테스트, 산출물 생성, 알림까지 CI의 전체 라이프사이클을 단일 파일로 관리합니다.

3. **에러 핸들링** - `post` 섹션을 통해 빌드 실패 시 자동 알림 및 후속 조치가 가능합니다.

4. **자격 증명 보안 관리** - Jenkins의 credentials 기능을 활용해 API 키, 토큰 등을 안전하게 관리할 수 있습니다.

5. **도커 지원** - 필요 시 `agent { docker 'node:14' }` 와 같이 도커 컨테이너 기반 빌드 환경을 쉽게 구성할 수 있습니다.

6. **파이프라인 시각화** - Jenkins UI에서 각 단계별 진행 상황과 결과를 시각적으로 확인할 수 있습니다.

---

## ✅ 6. 제출 항목 정리

### 📌 CI 파이프라인 다이어그램

추가 필요.

```mermaid
graph TD
A[개발자가 GitHub에 Push] --> B[Jenkins가 웹훅으로 감지]
B --> C[Checkout]
C --> D[Build: 프론트/백엔드]
D --> E[Lint 및 Test 수행]
E --> F[커버리지 및 산출물 저장]
F --> G[Discord 알림]
```

---

### 📌 설계 문서 요약

- **Git & GitHub 도입 이유**: 협업 효율 + 코드 관리 기반
- **Jenkins 선택 이유**: 유연한 파이프라인, 확장성, 고도화된 배포 대응
- **CI 흐름**: Push → 자동 빌드/테스트 → 커버리지 및 알림 → 산출물 보존

---

### 📌 설정 및 스크립트 명세

| 구성 요소 | 설명 |
|-----------|------|
| `Jenkinsfile` | 전체 파이프라인 흐름 선언 |
| Lint 도구 | ESLint (`frontend/`), SpotBugs (`backend/`) |
| Test | `pytest`, `JUnit`, `Jest` 사용 |
| Artifacts | EC2/S3에 zip으로 저장 |
| 알림 | Discord Webhook 호출 방식 (슬랙 대체 가능) |

---

## ✅ 추가 자료 (선택)

| 항목 | Before (1단계) | After (2단계) |
|------|----------------|---------------|
| 배포 실수율 | 수작업으로 약 30% 발생 | 빌드/테스트 실패 시 즉시 중단 |
| 배포 기록 | 수기 기록, 불명확 | Git 커밋 + Jenkins 로그 보존 |
| 빌드 일관성 | 개발자마다 환경 달라 문제 발생 | 공통 Jenkins 빌드 환경 통일 |
| 커버리지 확인 | 없음 | 테스트 커버리지 시각화 도입 예정 |

---

