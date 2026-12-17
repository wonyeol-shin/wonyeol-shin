# 👋 Hi there, I'm 

![header](https://capsule-render.vercel.app/api?type=venom&color=0:3b0764,100:c084fc&textColor=ffffff&text=WonYeolShin&animation=fadeIn)

# 장애를 재현하고 수치로 검증하는 백엔드 개발자
 
운영 현장에서 2년 7개월간 장애를 로그와 패킷으로 추적했고, 지금은 Java/Spring 백엔드를 만듭니다.
문제가 나면 **재현하고, 수치로 확인한 뒤 고치고, 틀렸으면 기록을 정정합니다.**
 
📧 lwy171400@gmail.com · ✍️ [Velog](https://velog.io/@lwy0335) · 📄 [포트폴리오](https://drive.google.com/file/d/1COT6f1Gwg9-LkT6BIAxgW-VvH7j9UbkW/view?usp=drive_link)
 
---
 
## About
 
- 보안 솔루션 엔지니어 2년 7개월(NAC·IPM·SDP): 고객사 서버·센서 구축과 운영, 로그·패킷 기반 장애 분석, 연구소와 결함 협업
- Java/Spring 백엔드 6개월 과정 수료 후 팀·개인 프로젝트 진행
- 정보처리기사 · SQLD · 리눅스마스터 1급 · AWS SAA(2023.02, 만료)
 
## Projects
 
### [Zelo](https://github.com/spa-2/zelo) · 4인 팀 · 2026.10~11
AI 채팅으로 상품 추천부터 견적·주문·결제까지 처리하는 커머스 플랫폼. **회원·인증, AWS 인프라·배포, 운영 안정성 담당.**
 
`Java 21` `Spring Boot` `Spring Security` `PostgreSQL` `Redis` `AWS` `Terraform` `GitHub Actions` `k6` `Prometheus·Grafana·Loki`
 
| 한 일 | 결과 |
|---|---|
| RDS failover 후 남은 분산락 추적 | 배송지 API 차단 26분 → 최대 60초, 락을 쥔 스레드가 응답 없는 DB 연결에서 멈춘 것을 락 소유자와 스레드 덤프로 확인 |
| 다중 탭 동시 재발급의 오탐 로그아웃 | rotated 표식 + Redis Lua 원자 교체, 20개 스레드 동시 요청에서 1건만 성공 |
| k6 단계 부하로 병목 분리 | 로그인은 앱 CPU, 결제는 RDS로 구분, 결제 구간 p95 2.76s → 945ms |
| 2 AZ 이중화와 장애 복구 테스트 | Redis 약 20초 · RDS 40~50초 내 자동 전환, 쓰기 유실 0건 |
 
- 📚 [Wiki: 인증·인프라 설계와 근거](https://github.com/spa-2/zelo/wiki/%ED%9A%8C%EC%9B%90-%EC%9D%B8%ED%94%84%EB%9D%BC)
- 🧪 [장애 복구 테스트 보고서](https://github.com/spa-2/zelo/blob/dev/docs/failover-test/REPORT.md) — 처음 진단이 틀렸던 부분을 재조사로 정정한 과정까지 남겼습니다.
- ⚠️ 서버는 비용 문제로 현재 중지 상태입니다. 시연 영상: [https://www.youtube.com/watch?v=hSEMOnHOh8Q&feature=youtu.be]
 
### [Commerce Plus](https://github.com/wonyeol-shin/commerce-plus) · 2026.09
상품 조회부터 장바구니·주문·실결제까지 이어지는 이커머스. **배포, 백엔드와 React 프론트엔드를 직접 구현.**
 
`Spring Boot` `JPA` `QueryDSL` `MySQL` `Caffeine` `PortOne` `React`
 
- 재고 10개에 100건을 동시에 주문하면 초과 주문이 생기는 상황을 **먼저 재현**한 뒤 비관적 락으로 해결
- 복합 인덱스 후보 4개를 EXPLAIN으로 비교해 선택, 상품 검색 26.0ms → 2.33ms
- 결제는 서버가 PortOne 결제 상태와 금액을 직접 조회해 대조
 
## Tech
 
| 분야 | 사용한 것 |
|---|---|
| Backend | Java 21, Spring Boot, Spring Security, JPA, QueryDSL |
| Data | MySQL, PostgreSQL, Redis(Redisson, Lua) |
| Infra | AWS(EC2·ASG·RDS·ElastiCache·CloudFront), Terraform, Docker, GitHub Actions |
| Ops | Linux, Ansible, tcpdump·Wireshark, Prometheus·Grafana·Loki, k6 |
 
## How I work
 
- **추측하지 않고 확인합니다.** 원인을 짐작해 조치하지 않고 로그·지표로 범위를 좁힙니다.
- **한계를 숨기지 않습니다.** 검증하지 못한 것은 "검증하지 못했다"고 적습니다.
- **AI 도구는 쓰되 통제합니다.** 규칙을 `AGENTS.md`로 정하고, CodeRabbit·SonarQube·테스트로 검증합니다.
 
## Now
 
- 학습 중: [ai 활용, 쿠버네티스]
- 찾는 것: Java/Spring 백엔드 개발자 (클라우드·DevOps 직무도 고려)
 
