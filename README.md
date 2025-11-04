# Inventory Management System

재고 관리 시스템

## 프로젝트 개요

재고 관리 시스템(Inventory Management)은 상품·입출고·재고 수량 등을 효율적으로 관리하기 위한 백엔드 서비스입니다.

## 기술 스택

### Backend
- **Java 21**
- **Spring Boot 3.5.7**
- **Spring Data JDBC**
- **Gradle 8.14.3**

### Database
- **H2 Database** (Development)
- **MySQL** (Production)

### Documentation
- **Springdoc OpenAPI 2.3.0** (Swagger UI)

### Libraries
- **Lombok** - 보일러플레이트 코드 감소
- **Jakarta Validation** - 데이터 유효성 검사

## 팀원

| Name | Email | GitHub |
|------|-------|--------|
| 김예일 | - | - |
| 김기찬 | - | - |
| 손성전 | - | - |
| 임나현 | iohyeonsz@gmail.com | [@iohyeon](https://github.com/iohyeon) |
| 유의진 | - | - |

## 프로젝트 구조

```
com.inventory
├── controller/      # REST API 컨트롤러
├── service/         # 비즈니스 로직
├── repository/      # 데이터 액세스 계층
├── domain/          # 도메인 모델
└── dto/             # 데이터 전송 객체
```

## 시작하기

### 필요 요구사항
- Java 21 이상
- Gradle 8.14.3

### 설치 및 실행

```bash
# 프로젝트 클론
git clone <repository-url>
cd inventory-management

# 빌드
./gradlew build

# 실행
./gradlew bootRun
```

### H2 콘솔 접속
- URL: http://localhost:8080/h2-console
- JDBC URL: jdbc:h2:~/test
- Username: sa
- Password: (공백)

### API 문서 (Swagger UI)
애플리케이션 실행 후 다음 URL에서 API 문서를 확인할 수 있습니다:
- http://localhost:8080/swagger-ui.html

## 주요 기능 (기능 추가 예정)

- 사용자 관리
  - 회원 가입
  - 로그인 ID 중복 체크
  - 비밀번호 변경
  - 회원 정보 수정

- 관리자 기능
  - 회원 목록 조회 (페이징, 검색)
  - 회원 상세 조회
  - 회원 정보


---

## Branch Strategy

본 프로젝트의 **Git Flow**를 설명합니다.
 **브랜치 전략과 협업 규칙을 명확히 정의하여 안정적이고 예측 가능한 개발 흐름을 유지**합니다.


```

main          ← 최종 배포 / 릴리스 브랜치. 태그로 버전 관리.
└── develop   ← 통합 테스트 및 개발 중간 병합 브랜치 
└── feature/*  ← 기능별 단위 작업 브랜치
└── hotfix/*   ← 긴급 수정 브랜치 (프로덕션 이슈 대응)

```

### 브랜치 역할
| 브랜치 | 역할                                                           | 머지 대상                         |
|---------|--------------------------------------------------------------|-------------------------------|
| `main` | 배포용 브랜치. 항상 안정 상태 유지. 태그로 버전 관리.                             | (릴리스 단계에서) `develop` → `main` |
| `develop` | 통합 테스트 및 스테이징 용도. **직접 커밋 금지**, PR만 머지.                      | `feature/*` → `develop`       |
| `feature/*` | 기능 단위 개발 브랜치 (ex: `feature/login`)                           | `develop`                     |
| `hotfix/*` | 배포 이후 긴급 수정 용도(프로덕션 긴급 수정(main에서 분기 → main/ develop 동시 반영).) | `main`, 그 후 `develop`에도 반영    |
| `release/*` | 대형 릴리스 준비 시 QA/문서/버전업 선작업용. | `develop`, 그 후 `main`에도 반영    |

---

## Workflow Guidelines

### 브랜치 생성
```bash
# 최신 develop 기준으로 분기
git checkout develop
git pull origin develop
git checkout -b feature/login
````

### 2️⃣ 커밋 컨벤션

| 타입    | 이모지 | 설명               |
|-------| --- | ---------------- |
| 초기 세팅 | `:tada:` | 프로젝트 초기화         |
| 새 기능  | `:sparkles:` | 새로운 기능 추가        |
| 버그 수정 | `:bug:` | 버그 수정            |
| 리팩터링  | `:recycle:` | 코드 개선 및 리팩터링     |
| 위치 변경 | `:truck:` | 리소스 이동, 이름 변경     |
| 코드 파일 | `:fire:`  | 코드/파일 삭제      |
| 구성 파일 | `:wrench:`  | 구성 파일 추가/삭제      |
| 문서    | `:memo:` | 문서 수정 (README 등) |
| 배포    | `:rocket:` | 배포 관련 작업 또는 빌드 설정 |

예시:

```bash
git commit -m ":sparkles: 로그인 기능 구현"
```

---

## 🔄 Pull Request (병합 규칙)
- 
1. **기능 개발** 완료 후 → `feature/*` 브랜치에서 PR 생성

  * 대상 브랜치: `develop`
  * 리뷰어 최소 1인 지정
  * CI (빌드 + 테스트) 통과 필수
  * feature 브랜치는 **3–5일 내** 머지 목표. 
  * 머지 전 `git fetch && git rebase origin/develop`(또는 최신 develop으로 Merge)로 **컨플릭트 사전 해소**.

2. **통합 테스트 완료 후** → `develop → main` PR 생성

  * 릴리스 버전 태그 (`v1.0.0`) 생성 
  * 배포 이력은 GitHub Releases 탭에 정리
  * main 머지 시 `vX.Y.Z` 태그(세맨틱 버전) 생성.

3. **긴급 이슈** → `hotfix/*` 브랜치 생성 후 `main`에 직접 PR

  * 배포 완료 후 `develop`에도 동일 수정 반영
  * `main`에서 `hotfix/critical-issue` 분기 → 테스트 후 **main에 우선 머지 & 태그**
  * 곧바로 `develop`에도 **역머지**.

4. **버전/릴리스**
  - **릴리스 브랜치가 필요할 때만** `release/x.y.z`를 만들어 QA·문서 처리 후 main, develop에 병합.

---

## 🛡️ Branch Protection Rules

| 브랜치       | 보호 설정                             | 비고 |
| --------- | --------------------------------- |----|
| `main`    | 직접 push 금지, 1명 이상 리뷰 필수, CI 통과 필수 |   |
| `develop` | 직접 push 금지, PR 통합만 허용             |   |

---

## ⚙️ Recommended Tools

* **GitHub Actions** : 자동 빌드 / 테스트 파이프라인
* **PR Template** : 변경 요약 및 테스트 방법 명시
* **Semantic Versioning** : 릴리스 버전 관리 (`v1.0.0` 형식)


---

## 📘 GIT Start

```bash
# 저장소 복제
git clone git@github.com:kt-techup-shopping/inventory-Management.git
cd inventory-Management

# 개발 브랜치로 이동
git checkout develop
```

---

> 본 레포는 모든 변경을 PR 을 통해 관리하며, 작고 명확한 단위로 병합하는 것을 원칙으로 합니다.

