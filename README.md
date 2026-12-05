![다닷 서비스 소개](docs/images/dadot-cover.png)

# 다닷 · Dadot

**공시 기반 기업 퀴즈와 직무 맞춤 면접으로 준비하는 기업 분석 서비스**

다닷은 취업 준비생이 기업의 사업과 특징을 퀴즈로 학습하고, AI 면접 연습으로 자신의 생각을 답변해 볼 수 있는 서비스입니다. Open DART에서 수집한 기업 공시를 학습 자료로 활용하고, OpenAI API를 통해 퀴즈 생성과 면접 질문·답변 평가 기능을 제공합니다.

이 저장소는 다닷 앱에 REST API를 제공하는 백엔드 서버입니다.

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 기업 퀴즈 | 기업 공시를 바탕으로 한 문제 풀이와 정답·해설 확인 |
| AI 면접 연습 | 준비 기업·직무 정보를 반영한 질문 생성과 답변 제출·AI 피드백 |
| 경험 관리 | 면접 준비에 활용할 경험 등록·수정 및 저장 |
| 학습 기록·복습 | 퀴즈 풀이 결과와 면접 답변·평가 기록 확인 |
| 로그인·온보딩 | 이메일·카카오·Apple 로그인 및 준비 기업·직무 설정 |

## 시스템 아키텍처

![다닷 시스템 아키텍처](docs/images/dadot-architecture.png)

- Flutter 앱과 Spring Boot 서버는 REST API로 통신합니다.
- 기업 공시는 Open DART API로 수집하고, 퀴즈 생성과 면접 질문·답변 평가에 OpenAI API를 활용합니다.
- 서버는 AWS EC2에서 Docker 컨테이너로 실행하며, 데이터는 Amazon RDS의 MariaDB에 저장합니다.
- GitHub Actions에서 빌드한 이미지를 GHCR에 저장하고, AWS Systems Manager를 통해 EC2에 배포합니다.

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Language | Java 21 |
| Framework | Spring Boot 4.1.1 |
| Database | MariaDB · Amazon RDS |
| Persistence | Spring Data JPA · JdbcTemplate |
| Migration | Flyway |
| Security | Spring Security · JWT |
| External API | Open DART API · OpenAI API · Kakao · Sign in with Apple |
| Infrastructure | AWS EC2 · Docker |
| CI/CD | GitHub Actions · GHCR · AWS Systems Manager |
| API Documentation | springdoc OpenAPI · Swagger UI |
| Test | JUnit · Mockito · MockMvc |
| Coverage | JaCoCo |
| Build | Gradle |
| Local Environment | Docker Compose |
