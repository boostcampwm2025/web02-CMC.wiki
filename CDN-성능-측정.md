# CDN으로 정적 파일 서빙에 대한 성능 측정

## 기존 구조 및 문제 제기
Nginx 에서 정적 파일과 API 응답을 모두 담당하고 있는 상태이다. **두 가지 문제점**이 존재하여 각각의 문제를 성능으로 측정하여 개선함을 증명한다.

현재 Nginx, FE, BE는 각각 도커 컨테이너로 인스턴스 안에 띄워져서 작동하고 있다.

```mermaid
graph LR
  Client(Client) --> Nginx{Nginx: 단일 진입점}
  Nginx --> FE[FE Container: /assets, /images]
  Nginx --> BE[BE Container: /api/**]
```


하나의 요청은 Nginx를 거쳐 정적 파일 서빙이면 FE 컨테이너로, API 요청이면 BE 컨테이너로 이동한다.

작업의 처리는 각 컨테이너에서 담당하지만 FE와 BE는 동일한 Nginx의 리소스를 공유하며 소모하고 있다.


- 현재 NCP Standard Server의 Nginx 스펙
    - Worker ⇒ 2 (CPU core 수)
    - Worker Connections ⇒ 1024 (워커 당 커넥션)
    - Nginx의 Max Connections = 2048
    
## 1️⃣ SPOF 문제 존재

```js
  stages: [
    { duration: "1m", target: 1200 },
    { duration: "2m", target: 1200 },
    { duration: "30s", target: 0 },
  ],
```
  
### 현상
VU(가상 사용자) 1,024명 초과 시점부터 `connection reset by peer`, `EOF` 에러 발생 및 신규 연결 거부하기 시작했다.


|Waterfall 측정| 실제 정적 파일 응답|
|----|---|
|![](https://velog.velcdn.com/images/d159123/post/55fcdf3d-37b6-4b21-a312-c9c1b9f86cf6/image.png)|![](https://velog.velcdn.com/images/d159123/post/97310bc4-2363-4c2a-976e-b69adb27dc20/image.png)|


VU를 점차 올려 1500명 정도의 유저를 투입시켰을 때는 SSL HandShake를 위한 속도가 지연되며 정적 파일 서빙에 문제가 발생하기 시작한다.


|Waterfall 측정| 실제 정적 파일 응답|
|----|---|
|![](https://velog.velcdn.com/images/d159123/post/2c8e1f74-b23e-4d2a-b78b-411962edb1fe/image.png)|![](https://velog.velcdn.com/images/d159123/post/179de845-8e31-4574-afbc-b3619201d3ee/image.png)|

### 원인 분석

Nginx의 `worker_connections`와 `worker` 수 제한으로 인해 실질 수용 가능한 최대 클라이언트 수가 **1,024명**으로 제한됨.

```
실질 max client = worker_connections × workers / 2
               = 1,024 × 2 / 2
               = 1,024

→ VU 1,024 초과 시점부터 신규 connection 거부
```

Nginx에서 Reverse Proxy를 사용하게되면 Clinet ↔ Nginx / Nginx ↔ Proxy Server를 위한 커넥션이 두 개씩 할당된다. 이에 대해 API 요청 부하에 대해 VU 1020명이 초과되면서 Nginx Connection을 모두 소모해버리며 TCP 연결이 거절되는 현상을 마주하였고 VU가 증가됨에 따라 SSL Handshanke 지연이 길어지며 정적 파일을 제대로 서빙하지 못하는 현상이 점차 발생하였다.

### 결과 
정적 파일 서빙의 역할을 기존 Nginx에서 CDN으로 옮겨, API 부하로 인해 Nginx에 문제가 발생하더라도 사용자가 페이지에 접근하지 못하는 SPOF 문제를 개선하였다. 

---

## 2️⃣ 트래픽 급증 시, 정적 파일 서빙 및 API 응답에 지연 발생

CDN 도입 전후의 데이터를 비교하여 정적 파일 서빙 분리가 API 및 리소스 응답 속도에 미치는 영향을 측정하였다.

### ① API 응답 속도 비교
```
  1. API만 요청
  2. 2400kb 정적 파일을 부하하고 있는 상황에서 단독으로 API 요청
  
  stages: [
    { duration: "30s", target: 50 }, // 램프업
    { duration: "1m", target: 50 }, // 유지
    { duration: "30s", target: 0 }, // 램프다운
  ],
```

'CDN으로 분리하여 Nginx가 API만 처리하게 되는 상황'과 'Nginx가 정적 파일 서빙과 API를 모두 처리하는 상황'으로 분리하여 테스트를 진행하였다. 


| 지표 | API + 정적 파일 부하 (기존) | API 단독 처리 (CDN 분리 후) | 개선율 |
| :--- | :---: | :---: | :---: |
| **평균 응답 시간 (avg)** | 71.0ms | 57.4ms | **약 19.2% 향상** |
| **중앙값 (P95)** | 152.7ms | 126.8ms | **약 17.0% 향상** |

API 평균 약 19.2% 빨라졌으며 중앙값 측정인 P(95) 기준으로 약 17% 개선되었다.

### ② API 부하 시, 정적 파일 서빙 속도 측정

API가 부하되는 상황에서 실제 `/entry`에 접속하여 정적파일을 제공받았을 때, 어느 정도로 정적 파일 서빙의 지연이 발생하는가에 대해 테스트해보았다.

|정상 응답|API 부하 지연|스파이크 발생 지연|
|----|---|--|
|![](https://velog.velcdn.com/images/d159123/post/b83b9e38-b875-4916-b8c7-846b149a4cbe/image.png)|![](https://velog.velcdn.com/images/d159123/post/b52191b4-91c9-4d2c-a606-7b351e4ce0ac/image.png)|![](https://velog.velcdn.com/images/d159123/post/6feeecf1-0e22-457e-8610-1c69dc3c4702/image.png)|

- **TTFB(Time to First Byte)**: 요청 후 첫 바이트 도착 시간까지
- **총**: TTFB + Content Download로 응답 본문을 전부 다 받을 때까지의 시간

| 리소스 | 부하 없음 (TTFB / 총) | 평균 부하 (TTFB / 총) | 스파이크 (TTFB / 총) |
|--|--|--|--|
| **정적 파일** |  |  |  |
| /entry | 14 / 16ms | 10 / 13ms | 10 / 14ms |
| index.js | 19 / 297ms | 17 / 347ms | 23 / 380ms |
| index.css | 19 / 79ms | 19 / 82ms | 24 / 75ms |
| gameLogo.png | 8 / 132ms | 13 / 277ms | 48 / 1566ms ⚠️ |
| onBoardingPeople1.png | 34 / 38ms | 68 / 133ms | 1198 / 1370ms ⚠️ |
| onBoardingPeople2.png | 80 / 84ms | 66 / 70ms | 1369 / 1729ms ⚠️ |
| bigTitle.png | 83 / 198ms | 74 / 325ms | 1359 / 3006ms ⚠️ |
| gameChat.png | 83 / 204ms | 69 / 175ms | 1036 / 2592ms ⚠️ |
| teamSelect.png | 86 / 88ms | 99 / 101ms | 1358 / 1549ms ⚠️ |
| attack.png | 30 / 189ms | 34 / 338ms | 13 / 2445ms ⚠️ |
| gameResult.png | 62 / 242ms | 35 / 254ms | 344 / 3059ms ⚠️ |
| Galmuri14.ttf | 53 / 916ms | 64 / 1267ms ⚠️ | 20 / 4246ms ⚠️ |
| logo.svg | 53 / 137ms | 39 / 168ms | 162 / 1727ms ⚠️ |


 #### 분석
 
부하가 없는 상황과 비교했을 때 TTFB는 큰 차이를 보이지 않았으나, 총 응답 시간 기준 중앙값은 **약 1.28배 증가 (137ms → 175ms)** 하였으며 스파이크 발생 시에는 **약 12.6배 증가 (137ms → 1727ms)** 하였다.

이는 다수의 클라이언트가 동시에 Nginx 리소스를 공유하면서 대역폭 경합이 발생하였고 이로 인해 정적 파일을 응답해오는 구간에서 병목 현상이 발생한 것으로 보인다.


---

## 🚩 그래서 CDN을 통해 어떻게 개선되었나

### 1️⃣ 비용 절감

CDN을 사용하지 않고 하나의 서버 인스턴스를 더 띄워서 정적 파일을 서빙할 수 있다. 
하지만 현재 우리 서비스의 상황을 고려하였을 때, **CDN의 비용이 더 저렴하다.**

(Naver Cloud Platform 기준으로 요금을 산출해보았다.)

- **서버 인스턴스 생성**
    1. Micro 서버 (CPU 1EA, 1GB) - 월 13,000원
    2. Standard 서버 (CPU 2EA, 8GB) - 월 82,240원
    
   
- **Global Edge + Object Storage**
    - Global Edge
        - 10TB 이하 한국 - 1 GB당 84원
        - 요청 10,000건 당 10원
    - Object Storage
        - 1PB 이하 - 1 GB당 28원
    - 요금 산출
        - Global Edge:
            - `/entry` 페이지에서 접속했을 때를 기준으로 판단
            - 요청당 평균 Bytes:  10 MB
        - Object Storage:
            - 현재 48.21MB 저장 → 28원

(Micro 서버는 이미 DB 서버로 사용 중이라 생성 불가)

`/entry` 에 진입 시, **총 15개의 요청**이 발생하며 서비스 규모에 따라 **최대 일 방문자를 100명**이라 가정하였다. 

- 방문자 한 명의 페이지 접근 시, 10MB 리소스 요청 발생
- 일 방문자 100명 × 10 MB = 1,000 MB/일
- 월 1,000 MB × 30 = 30,000 MB = 약 29.3 GB/월
- 29.3 GB × 84원 = **약 2,461원**

`micro` 서버의 **월 사용량인 13,000원**을 기준으로 비교하였을 때,

- Global Edge 서비스에서 한 달에 약 **154GB**의 요청 전송량 요금과 동일하다.
- **일 51GB**의 요청 전송이 가능하다.
- 일 방문자 약 **5222명**까지 수용 가능하다.

이를 비교하였을 때, 일 방문자 100명 미만인 현재 서비스에서 서버 구축 비용에 비해 약 **81% 절감**하여 정적 파일을 서빙할 수 있다.

### 2️⃣ 서버 관리에 대한 안정성

서버를 생성하여 정적 파일을 제공한다면 서버의 안정성을 직접 관리해야 한다는 부담감이 존재한다.

하지만 NCP Global Edge 서비스를 사용한다면
  - 컨텐츠 캐싱
  - 서버 보안 관리 - DDoS / SSL 인증서 / 요청 필터링
  - 서버 가용성 관리
  - 사용자에게 가장 가까운 Edge Server에서 파일 제공

등 NCP에서 자동으로 관리해주기 때문에 관리 비용이 줄어든다.

### 3️⃣ SPOF 문제 및 Nginx 서버 안정성 개선

위 게시글 내용에서 테스트한 내용을 토대로 수치를 작성해보자면,

1. VU 1500이 동시에 Connection 연결을 시도하며 API 요청을 무수히 보내더라도, CDN을 통한 정적 파일 서빙을 유지되기 때문에 **SPOF 문제를 개선**하였다.
2. 정적 파일 요청에 부하가 발생하는 상황에서 API 요청 시, **P(95) 기준으로 약 17% 의 더 빠른 응답 속도**를 보여주었다.
3. Nginx에서 API 부하가 발생하는 상황에서 `/entry` 페이지에 접속하였을 때, 총 응답 시간 기준 중앙값은 **약 1.28배 증가 (137ms → 175ms)** 하였으며 스파이크 발생 시에는 **약 12.6배 증가 (137ms → 1727ms)** 하였다.