<img width="1351" height="811" alt="image" src="https://github.com/user-attachments/assets/1507b7bd-f559-4b70-a607-1aa2652b6e7a" />

### Prometheus

Prometheus는 SoundCloud에서 만든 오픈소스 시스템 모니터링 및 경고 툴킷으로 현재는 독립적으로 오픈소스로 운영되고 있다.

### Grafana

Grafana는 오픈 소스 시각화 및 분석 소프트웨어로 로그 및 추적을 쿼리, 시각화, 경고 및 탐색할 수 있다. 시계열 데이터베이스(TSDB) 데이터를 통찰력 있는 그래프와 시각화로 전환하는 도구를 제공한다.

### Cadvisor

Cadvisor는 (Container Advisor)로 컨테이너에서 실행되는 애플리케이션의 매트릭을 수집, 처리 및 시각화 하는데 사용이된다. Cadvisor는 CPU, 메모리, 네트워크 I/O, 디스크 I/O 등의 성능 지표를 실시간으로 모니터링하고 시각화 할 수 있는 UI를 제공한다.

---

## **아키텍처 요약**

- **Prometheus**가 아래 타깃을 5초 주기로 스크레이핑
    - backend:3000/metrics (NestJS + prom-client)
    - [[cadvisor (line 8080)](https://file+.vscode-resource.vscode-cdn.net/Users/steve/.vscode/extensions/openai.chatgpt-0.4.67-darwin-arm64/webview/#)](https://file+.vscode-resource.vscode-cdn.net/Users/steve/.vscode/extensions/openai.chatgpt-0.4.67-darwin-arm64/webview/#) (컨테이너 리소스)
    - [[prometheus (line 9090)](https://file+.vscode-resource.vscode-cdn.net/Users/steve/.vscode/extensions/openai.chatgpt-0.4.67-darwin-arm64/webview/#)](https://file+.vscode-resource.vscode-cdn.net/Users/steve/.vscode/extensions/openai.chatgpt-0.4.67-darwin-arm64/webview/#) (자기 자신)
- **Grafana**는 프로비저닝으로 데이터소스/대시보드를 자동 로딩
    - 데이터소스: Prometheus
    - 대시보드: HTTP REST, Socket Events, System & Containers
- **cAdvisor**는 Docker 컨테이너별 CPU/메모리/네트워크 등 리소스 지표 제공

---

## **수집 지표 설계 - BE**

백엔드는 prom-client로 **HTTP + Socket 지표**를 직접 수집합니다

**HTTP 지표**

- http_request_duration_seconds (Histogram)
- http_requests_total (Counter)
- 라벨: method, route, status_code

**Socket 지표**

- socket_event_duration_seconds (Histogram)
- socket_events_total (Counter)
- socket_event_errors_total (Counter)
- socket_active_connections (Gauge)

특히 Socket 이벤트는 **p95 처리시간, 이벤트별 성공/실패 비율, 동시 접속 수**를 보려는 목적이 컸기 때문에 전용 지표를 따로 뒀습니다.

---

## Grafana 대시보드 상세 설명

<img width="1508" height="1082" alt="image" src="https://github.com/user-attachments/assets/392645a3-176d-485b-bf3e-bca88cc3b04a" />

### 1) System & Containers

- CPU Usage (cores) by container: 컨테이너별 CPU 사용량(코어 기준). 부하 증가 시 CPU 병목 여부 확인
- **Memory Working Set by container** : 컨테이너별 실제 사용 중인 메모리. 누수/메모리 압박 탐지.
- **Memory Working Set by container** : 컨테이너별 실제 사용 중인 메모리. 누수/메모리 압박 탐지.
- **Network RX/TX by container** : 컨테이너별 네트워크 수신/송신 대역폭. 네트워크 병목/과다 트래픽 확인.
- **Filesystem Usage by container** : 컨테이너별 파일시스템 사용량. 디스크 사용 급증 여부 확인.

### 2) HTTP REST

- **Request Rate (RPS) by route/method** : 라우트+메서드 기준 초당 요청 수. 부하 크기/패턴 파악.
- **5xx Error Rate by route** : 라우트별 5xx 비율. 서버 오류 집중 구간 확인.
- **p95 Latency by route/method** : 라우트+메서드별 p95 지연(초). 사용자 체감의 상위 지연.
- **p99 Latency by route/method**: 라우트+메서드별 p99 지연(초). 최악 구간(꼬리 지연) 확인.
- **Average Latency by route/method** : 평균 지연(초). 전체 처리 성능의 기본 지표.
- **Status Code Breakdown** : 라우트+메서드+상태코드별 요청 비율. 오류/리다이렉션 분포 확인.
- **Service Action p95 by action** : 서비스 레이어 액션별 p95 처리시간. 라우트 밖 병목 분리.
- **Service Action p99 by action** : 서비스 레이어 액션별 p99 처리시간. 꼬리 지연 원인 파악.
- **Service Action Average by action** : 서비스 레이어 액션 평균 처리시간.
- **Service Action Error Rate by action** : 액션별 에러 비율. 내부 로직 실패 구간 파악.

### 3) Socket Events

- **Event Rate by status** : 이벤트별 처리율(초당). 부하가 어떤 이벤트에 집중되는지 확인.
- **Handling Time p50/p95/p99 by event** : 이벤트별 중앙값/상위 지연/꼬리 지연(초). 체감 성능 핵심.
- **Average Handling Time by event/status** : 이벤트+상태별 평균 처리시간(초). 성공/실패 성능 분리.
- **Socket Errors by event** : 이벤트별 에러 발생률(초당). 실패가 집중되는 이벤트 확인.
- **Service Action p95 by action** : 서비스 레이어 액션별 p95 처리시간. 이벤트 처리 병목 분리.
- **Service Action Average by action** : 서비스 레이어 액션별 평균 처리시간.
- **Active Socket Connections** : 현재 활성 소켓 수. 동시 접속 규모 확인.
- **Connection Events (rate)** : connect/disconnect/connect_error 발생률. 연결 품질/불안정 확인.
- **Service Action p99 by action**: 서비스 레이어 액션별 p99 처리시간.
- **Service Action Error Rate by action**: 서비스 레이어 액션별 에러 비율.

---

## **왜 Grafana + Prometheus + cAdvisor인가?**

### **1. 운영 난이도 대비 가시성**

- Docker Compose로 바로 실행 가능 (로컬/배포 모두 동일)
- Grafana 프로비저닝으로 **대시보드 자동 구성**
- 백엔드에서 직접 지표 노출 → 별도 에이전트 필요 없음

### **2. 기술 스택 적합성**

- Prometheus는 **pull 기반**이라 서비스가 재시작/스케일될 때도 안정적
- HTTP + Socket 지표를 **prom-client만으로 커스텀 정의 가능**
- cAdvisor로 **컨테이너 단위 자원 지표**를 즉시 확보

### **3. 비용/벤더 종속 최소화**

- 전부 오픈소스
- 클라우드 종속 없이 동일 구성 유지

---

## **다른 모니터링 전략들과 비교**

### **A) SaaS APM (Datadog, New Relic 등)**

**장점**

- 알림/대시보드/트레이싱까지 올인원
- 설정이 간단

**단점**

- 비용 증가
- 벤더 종속
- 로컬/테스트 환경 재현 어려움

→ 단기/프로토타입에는 적합하지만, 팀/프로젝트 규모가 크지 않은 상황에서는 과투자 가능성이 높음.

---

### **B) ELK/EFK 스택 (Elasticsearch + Logstash/Fluentd + Kibana)**

**장점**

- 로그 기반 분석에 매우 강력

**단점**

- **메트릭 중심 모니터링**에는 과함
- 운영 비용과 리소스가 큼
- Socket 지표처럼 구조적 지표에는 Prometheus가 더 직관적

→ 로그 분석은 필요하지만, 메트릭 모니터링 목적에는 ELK가 과한 선택.

---

### **C) InfluxDB + Telegraf + Grafana**

**장점**

- 시계열 DB로 강력
- Telegraf로 다양한 시스템 지표 수집 가능

**단점**

- Prometheus 생태계 대비 커뮤니티/가이드 적음
- 서비스별 메트릭을 직접 노출하려면 여전히 커스텀 작업 필요

→ Prometheus 쪽이 표준화된 예제와 호환성이 더 좋음.