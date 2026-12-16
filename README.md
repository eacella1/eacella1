## Hi there 👋

<!--
**eacella1/eacella1** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

## 백엔드 개발자 이웅입니다.

현장의 문제를 기술로 해결하고, 대용량 트래픽 환경에서도 안정적인 시스템을 설계하는 백엔드 개발자입니다.  
학습한 CS 지식과 프로젝트 트러블슈팅 과정을 꾸준히 기록하고 공유합니다.

<br/>

### 🛠 Tech Stack

**Backend**
<p>
  <img src="https://img.shields.io/badge/Java_21-007396?style=for-the-badge&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_Boot_4.0-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_Legacy-6DB33F?style=for-the-badge&logo=spring&logoColor=white"/>
  <img src="https://img.shields.io/badge/MyBatis-000000?style=for-the-badge&logo=mybatis&logoColor=white"/>
</p>

**Database & Cache**
<p>
  <img src="https://img.shields.io/badge/PostgreSQL_16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Oracle_DB-F80000?style=for-the-badge&logo=oracle&logoColor=white"/>
  <img src="https://img.shields.io/badge/Redis_7-DC382D?style=for-the-badge&logo=redis&logoColor=white"/>
</p>

**Infra & Tools**
<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS_EC2-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</p>

<br/>

### 🚀 Projects

#### 1. TAGO - 실시간 KTX 열차 예매 시스템
> **기간:** 2026.11.16 ~ 2026.12.09 (4인 팀 프로젝트 / 팀장)  
> **기술 스택:** Java 21, Spring Boot 4.0, MyBatis, PostgreSQL 16, Redis 7, React 19, Nginx, Docker Compose, AWS EC2  
> **링크:** [GitHub Repository](https://github.com/[깃허브_아이디]/[TAGO_리포지토리명])

* **대기열 및 트래픽 제어:** Redis `ZSet`과 `INCR`을 활용한 실시간 진입 대기열 구현으로 순간 트래픽 폭주 방어
* **동시성 제어 및 결제 정합성:** Redisson 분산 락으로 좌석 중복 선점을 방지하고, Redis `SETNX` 기반 멱등성 키를 적용해 중복 결제 차단
* **실시간 좌석 동기화:** SSE(Server-Sent Events)를 도입해 다수 사용자 간 좌석 상태 변경 실시간 반영
* **아키텍처 및 부하 테스트:** Web·Cache·DB를 분리한 3-Tier 아키텍처 구성 및 Nginx 리버스 프록시 적용, `k6`·`Prometheus`·`Grafana`를 활용한 병목 지점 검증 및 개선

<br/>

#### 2. YA900 - 야구 데이터 및 커뮤니티 웹 서비스
> **기간:** 2026.09.16 ~ 2026.10.20 (팀 프로젝트)  
> **기술 스택:** Java, Spring Legacy, Oracle DB  
> **링크:** [GitHub Repository](https://github.com/[깃허브_아이디]/[YA900_리포지토리명])

* Spring MVC 패턴 기반의 백엔드 API 설계 및 비즈니스 로직 구현
* Oracle DB 데이터 모델링 및 서비스 주요 조회 쿼리 작성

<br/>

### 📚 Education & Certification
* **한국정보교육원** | Java 풀스택 및 생성형 AI 서비스 개발 과정 수료 (2026.06 ~ 2026.12)
* **SQLD (SQL 개발자)** | 한국데이터산업진흥원 (2026.11 응시)

<br/>

### 🔗 Links & Contact
<p>
  <a href="https://velog.io/@[벨로그_아이디]"><img src="https://img.shields.io/badge/Velog-20C997?style=for-the-badge&logo=velog&logoColor=white"/></a>
  <a href="mailto:[이메일_주소]"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
</p>
