# avg27 · AI 장애 분석과 복구 자동화

배포 후 장애가 나면 **AI가 근거를 제시**하고, **사람이 승인하면 롤백**한 뒤 실제 주문으로 **정상화를 재검증**해요. 코드 결함이 의심되면 일회성 AI Worker가 재현 테스트와 수정안을 만들고 **Draft PR**까지 열어요.

```
Grafana 경보 → Spring Boot (기록·분석·권한) → LLM 원인 후보
            → Grafana 플러그인에서 승인 → n8n → 롤백 → 재검증 → Discord
```

## 저장소

| 저장소 | 설명 | 기술 |
|---|---|---|
| [backend](https://github.com/avg27/backend) | 장애 대응 백엔드 | Java 21 · Spring Boot · PostgreSQL |
| [frontend](https://github.com/avg27/frontend) | 근거 확인·승인 화면 | React · TypeScript · Grafana App Plugin |
| [infra](https://github.com/avg27/infra) | 전체 실행 환경 | Docker Compose · Prometheus · Loki |
| [n8n-workflows](https://github.com/avg27/n8n-workflows) | 승인·복구·알림 연결 | n8n · Discord |
| [demo-order-service](https://github.com/avg27/demo-order-service) | 장애 데모 대상 | Spring Boot |
| [docs](https://github.com/avg27/docs) | 기획서 · ADR · 회의록 | |
| [claude-plugins](https://github.com/avg27/claude-plugins) | 팀 공용 Claude Code 스킬 | Claude Code 플러그인 |

## 단계

1. 감지 · 분석 · 근거 조회
2. 승인 롤백과 재검증 ← **첫 데모**
3. 재현 테스트와 Draft PR
4. 다른 장애 유형 확장
