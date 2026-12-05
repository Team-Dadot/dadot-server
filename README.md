![다닷 서비스 소개](docs/images/dadot-cover.png)

# 다닷 · Dadot

**기업을 이해하는 학습부터 직무 맞춤 면접 연습까지 이어지는 기업 분석 서비스**

다닷은 기업 공시를 바탕으로 기업의 사업과 특징을 퀴즈로 학습하고, AI 면접 연습을 통해 자신만의 답변을 준비할 수 있도록 돕는 서비스입니다.

Open DART에서 수집한 공시 자료와 OpenAI API를 활용해 기업 퀴즈, 면접 질문 생성, 답변 평가 기능을 제공합니다. 학습 결과와 면접 피드백을 기록해 반복해서 복습할 수 있습니다.

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 기업 퀴즈 | 기업 공시 기반 퀴즈 풀이, 정답·해설 확인 및 결과 기록 |
| AI 면접 연습 | 준비 기업·지원 직무를 반영한 질문 생성, 답변 제출 및 AI 평가·피드백 |
| 경험 관리 | 면접 준비에 활용할 개인 경험 등록·수정 및 저장 |
| 학습 기록·복습 | 기업별 퀴즈 풀이 결과와 면접 답변·평가 기록 조회 |
| 회원 인증·온보딩 | 이메일·카카오·Apple 로그인, 준비 기업 및 지원 직무 설정 |

## 시스템 아키텍처

![다닷 시스템 아키텍처](docs/images/dadot-architecture.png)

다닷 서버는 도메인별로 기능을 구분한 하나의 Spring Boot 애플리케이션으로 구성되어 있습니다.

Flutter 앱과 REST API로 통신하며, Open DART를 통한 공시 수집과 OpenAI를 활용한 퀴즈·면접 기능을 제공합니다. 서버는 AWS EC2의 Docker 컨테이너에서 실행하고, 서비스 데이터는 Amazon RDS의 MariaDB에 저장합니다.

### 서버 구성

| 패키지 | 역할 |
| --- | --- |
| `domain` | 인증, 기업, 공시, 퀴즈, 면접, 경험 등 서비스 기능을 도메인별로 관리합니다. |
| `infrastructure` | Open DART, OpenAI, 소셜 로그인, 메일 등 외부 시스템과의 연동을 담당합니다. |
| `global` | 공통 응답과 예외 처리, 보안, 애플리케이션 설정을 관리합니다. |

각 도메인은 Controller, Service, Repository를 중심으로 요청 처리, 비즈니스 로직, 데이터 접근 역할을 구분합니다. 데이터베이스 스키마 변경은 Flyway 마이그레이션으로 관리합니다.

### 배포 구성

GitHub Actions에서 테스트와 빌드를 수행하고, 생성한 Docker 이미지를 GHCR에 저장합니다. 이후 AWS Systems Manager를 통해 EC2에 배포하며, 이미지 다이제스트를 사용해 배포할 이미지 버전을 지정합니다.

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Language | Java 21 |
| Framework | Spring Boot 4.1.1 |
| Database | MariaDB |
| Persistence | Spring Data JPA, JdbcTemplate |
| Migration | Flyway |
| Security | Spring Security, JWT |
| External API | Open DART API, OpenAI API, Kakao, Sign in with Apple |
| Infrastructure | AWS EC2, Amazon RDS, Docker |
| CI/CD | GitHub Actions, GHCR, AWS Systems Manager |
| API Documentation | springdoc OpenAPI, Swagger UI |
| Test | JUnit, Mockito, MockMvc |
| Coverage | JaCoCo |
| Build | Gradle |
| Local Environment | Docker Compose |
