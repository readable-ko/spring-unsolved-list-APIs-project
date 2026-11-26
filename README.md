# UGH (Unsolved Guideline for HGU) — 웹 서버

소속 대학 학생 중 아직 아무도 풀지 않은 백준 문제를 찾아 도전하고 공유하는 서비스의 Spring Boot 웹 서버입니다.
개인 프로젝트 · 2024.06 ~ 2024.08 · 1인 기획·설계·개발

## 구성

solved.ac API → [수집 파이프라인 (Python)](https://github.com/readable-ko/pipeline-unsolved-list-APIs-project) → RabbitMQ → MySQL → **웹 서버 (이 저장소)** → 화면

외부 API에는 호출 제한이 있고 수집은 오래 걸립니다. 수집 작업이 사용자 조회 응답에 영향을 주지 않도록 수집과 서빙을 메시지 큐로 나누고, 저장소와 배포 주기도 분리했습니다.

## 주요 기능

- 미해결 문제 조회: JPA Specification과 서브쿼리로 교내에서 이미 풀린 문제를 제외하고, 키워드·티어 범위 필터를 조합
- 기여도 랭킹: 교내에서 해당 사용자만 푼 문제 수를 집계
- 소셜 로그인: Google·Kakao·Naver 인증 처리를 전략 패턴으로 분리하고 로컬 계정과 구분
- 이메일 인증: 인증코드를 Redis에 TTL 300초로 저장
- 질문·답변 게시판

## 기술 스택

Java 17 · Spring Boot 3.3 · Spring Data JPA · Spring Security + OAuth2 Client · Thymeleaf · MySQL · Redis

## 실행

DB·Redis·OAuth·메일 설정(`application*.properties`)은 개인 정보가 들어 있어 저장소에 포함하지 않았습니다. 설정 파일을 준비한 뒤 `./gradlew bootRun`으로 실행합니다.
