<h2>현재 상황</h2>
<p>Nginx 에서 정적 파일과 API 응답을 모두 담당하고 있는 상태</p>
<p>두 가지 문제점이 존재하여 각각의 문제를 성능으로 측정하여 개선함을 증명한다.</p>
<p>현재 Nginx, FE, BE는 각각 도커 컨테이너로 인스턴스 안에 띄워져서 작동하고 있다.</p>
<p>하나의 요청은 Nginx를 거쳐 정적 파일 서빙이면 FE 컨테이너로, API 요청이면 BE 컨테이너로 이동한다.</p>
<p>작업의 처리는 각 컨테이너에서 담당하지만 FE와 BE는 동일한 Nginx의 리소스를 공유하며 소모한다.</p>
<pre><code class="language-jsx">Client
  └── Nginx (단일 진입점)
        ├── /assets, /images → FE Container
        └── /api/**          → BE Container
</code></pre>
<h2>1️⃣ SPOF 문제 존재</h2>
<ul>
<li>현재 NCP Standard Server의 Nginx 스펙
<ul>
<li>Worker ⇒ 2 (CPU core 수)</li>
<li>Worker Connections ⇒ 1024 (워커 당 커넥션)</li>
<li>Nginx의 Max Connections = 2048</li>
</ul>
</li>
</ul>
<pre><code class="language-jsx">  stages: [
    { duration: &quot;1m&quot;, target: 1200 },
    { duration: &quot;2m&quot;, target: 1200 },
    { duration: &quot;30s&quot;, target: 0 },
  ],
</code></pre>
<p>VU가 1,024를 초과하는 시점부터 신규 TCP 연결이 서버에 의해 강제로 종료되었다.</p>
<pre><code class="language-jsx">read: connection reset by peer
EOF
</code></pre>
<ul>
<li><code>connection reset by peer</code>: 서버가 TCP 연결에 RST 패킷을 보내 강제 종료</li>
<li><code>EOF</code>: 서버가 응답 없이 연결을 닫음</li>
</ul>
<p>이로 인해 /entry 페이지 접속 시 Connection 연결 지연 또는 연결 불가 현상이 발생하였다.</p>

<img width="800" alt="image" src="https://github.com/user-attachments/assets/bda0d0f1-0607-4f36-bdd6-fc0b89cb6595" />


<img width="800" alt="image" src="https://github.com/user-attachments/assets/f825ffe1-002c-42f4-a486-ef78a5c57d04" />

<p>VU 를 점차 올려 테스트할수록 SSL HandShake를 위한 속도가 지연되며 정적 파일 서빙에 문제가 발생하기 시작한다.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/1c8e5665-e778-488f-a96e-e377ce676df1" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/bd18ae74-c707-4ef1-9dda-c2cc82887f42" />


<h3>원인 분석</h3>
<p>k6의 VU는 keepalive로 Connection을 유지한다.</p>
<p>즉, VU 수 = 살아있는 TCP Connection 수이며, VU가 점진적으로 증가함에 따라 아래 시점에서 한도를 초과한다.</p>
<pre><code class="language-jsx">실질 max client = worker_connections × workers / 2
               = 1,024 × 2 / 2
               = 1,024

→ VU 1,024 초과 시점부터 신규 connection 거부
</code></pre>
<p>Nginx에서 Reverse Proxy를 사용하게되면 Clinet ↔ Nginx / Nginx ↔ Proxy Server를 위한 커넥션이 두 개씩 할당된다. 이에 대해 API 요청 부하에 대해 VU 1020명이 초과되면서 Nginx Connection을 모두 소모해버리며 TCP 연결이 거절되는 현상을 마주하였고 VU가 증가됨에 따라 SSL Handshanke 지연이 길어지며 정적 파일을 제대로 서빙하지 못하는 현상이 점차 발생하였다.</p>
<p>정적 파일 서빙에 대해 CDN으로 분리하여 API 부하로 인해 사용자가 페이지에 접근하지 못하는 현상을 개선하였다.</p>
<h2>2️⃣ 트래픽 급증 시, 정적 파일 서빙 및 API 응답에 지연 발생</h2>
<p>CDN으로 정적 파일 서빙을 분리하면 Nginx는 API 요청만 처리하게 된다.</p>
<p>이때 &quot;정적 파일 서빙과 API를 동시에 처리하는 경우&quot; 와 &quot;API만 처리하는 경우&quot; 를 비교하여
CDN 분리가 API 응답 속도에 미치는 영향을 수치로 증명한다.</p>
<pre><code class="language-jsx">  1. API만 요청
  2. 2400kb 정적 파일을 부하하고 있는 상황에서 단독으로 API 요청
  
  stages: [
    { duration: &quot;30s&quot;, target: 50 }, // 램프업
    { duration: &quot;1m&quot;, target: 50 }, // 유지
    { duration: &quot;30s&quot;, target: 0 }, // 램프다운
  ],
</code></pre>
<p>Static 부하가 Nginx의 Connection 및 Worker 리소스를 점유하고 있는 상태에서,</p>
<p>API 요청을 독립적으로 수행하여 정적 파일 서빙이 API 응답시간에 미치는 영향을 측정하였다.</p>

지표 | API 테스트 | Static 테스트
-- | -- | --
avg | 57.4 | 71
min | 15.4 | 14.5
med | 47.0 | 60.1
max | 546.3 | 486.3
p(90) | 98.1 | 123.7
p(95) | 126.8 | 152.7

API 평균 약 19.2% 빨라졌으며 중앙값 측정인 P(95) 기준으로 약 17% 개선되었다.

두 번째로 만약 API가 부하되는 상황에서 실제 /entry에 접속하여 정적파일을 제공받았을 때, 어느 정도로 정적 파일 서빙의 지연이 발생하는가에 대해 테스트 해보았다.

```js
 stages: [
    { duration: "1m", target: 300 }, // 1분간 VU 0→200 급상승 (RPS 폭증 관찰)
    { duration: "5m", target: 300 }, // 5분간 200 VU 유지 (지속 부하로 브레이크포인트 찾기)
    { duration: "30s", target: 0 }, // 30초 내 급하강 (graceful ramp down)
  ],
```

<img width="800" alt="image" src="https://github.com/user-attachments/assets/24ba0115-fa94-4601-ad12-88a97ad29775" />
<img width="800" alt="image" src="https://github.com/user-attachments/assets/509eef8b-e561-4fab-ba96-035208ecb8f4" />
<img width="800" alt="image" src="https://github.com/user-attachments/assets/9e763397-6aec-4a9d-a3ff-e3aeee483e05" />

<ul>
<li>TTFB(Time to First Byte): 요청 후 첫 바이트 도착 시간까지</li>
<li>총: TTFB + Content Download로 응답 본문을 전부 다 받을 때까지의 시간</li>
</ul>

리소스 | 부하 없음 (TTFB / 총) | 평균 부하 (TTFB / 총) | 스파이크 (TTFB / 총)
-- | -- | -- | --
정적 파일 |   |   |  
/entry | 14 / 16ms | 10 / 13ms | 10 / 14ms
index.js | 19 / 297ms | 17 / 347ms | 23 / 380ms
index.css | 19 / 79ms | 19 / 82ms | 24 / 75ms
gameLogo.png | 8 / 132ms | 13 / 277ms | 48 / 1566ms ⚠️
onBoardingPeople1.png | 34 / 38ms | 68 / 133ms | 1198 / 1370ms ⚠️
onBoardingPeople2.png | 80 / 84ms | 66 / 70ms | 1369 / 1729ms ⚠️
bigTitle.png | 83 / 198ms | 74 / 325ms | 1359 / 3006ms ⚠️
gameChat.png | 83 / 204ms | 69 / 175ms | 1036 / 2592ms ⚠️
teamSelect.png | 86 / 88ms | 99 / 101ms | 1358 / 1549ms ⚠️
attack.png | 30 / 189ms | 34 / 338ms | 13 / 2445ms ⚠️
gameResult.png | 62 / 242ms | 35 / 254ms | 344 / 3059ms ⚠️
Galmuri14.ttf | 53 / 916ms | 64 / 1267ms ⚠️ | 20 / 4246ms ⚠️
logo.svg | 53 / 137ms | 39 / 168ms | 162 / 1727ms ⚠️
API |   |   |  
/api/auth/me | 53 / 134ms | 184 / 282ms | 330 / 1876ms ⚠️


<p>즉, Connection 한도 문제가 아니라 <strong>다수의 클라이언트가 대용량 파일을 동시에 수신하면서 Nginx의 처리 대역폭을 경합</strong>하는 현상이다.</p>
<p>API 부하가 증가할수록 Nginx Worker가 소모되고, 정적 파일 전송에 할당되는 처리 리소스가 줄어들어 개별 파일 전송 속도가 저하된다.</p>
<!-- notionvc: a168684f-d8a3-48bb-854c-f82f30ae54c8 -->