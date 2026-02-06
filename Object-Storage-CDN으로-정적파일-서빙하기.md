## ❓ CDN이 뭐에요?

### 개요

Content Delivery Network(CDN)은 **웹 콘텐츠를 세계 곳곳에 있는 여러 서버에 분산하여 저장하는 분산 서버 네트워크 시스템**으로 사용자 위치에 맞게 정적인 웹 콘텐츠를 빠르게 전달할 수 있는 장점이 존재한다.

- 미국에 있는 유저가 코문철 서비스를 사용한다면, 미국에서 한국의 NCP 서버까지 요청을 보내서 홈페이지를 로드하거나 필요한 동영상 및 이미지를 다운받아야 하는 문제가 발생한다!
- 마찬가지로 한국에서 유명하지 않은 어떤 미국 웹사이트를 접속하게 된다면 어느 정도 시간이 흘러야 웹페이지가 로딩되는 현상이 발생한다.

이러한 문제처럼 **거리가 길어질수록 이에 비례하여 요청 / 응답의 속도가 느려지기 때문에** 이를 개선하고자 전 세계 곳곳에 여러 CDN 서버를 분산하여 빠르게 파일을 제공할 수 있는 시스템이다.

### CDN 서버 종류

## ❓ CDN이 뭐에요?

### 개요

Content Delivery Network(CDN)은 **웹 콘텐츠를 세계 곳곳에 있는 여러 서버에 분산하여 저장하는 분산 서버 네트워크 시스템**으로 사용자 위치에 맞게 정적인 웹 콘텐츠를 빠르게 전달할 수 있는 장점이 존재한다.

- 미국에 있는 유저가 코문철 서비스를 사용한다면, 미국에서 한국의 NCP 서버까지 요청을 보내서 홈페이지를 로드하거나 필요한 동영상 및 이미지를 다운받아야 하는 문제가 발생한다!
- 마찬가지로 한국에서 유명하지 않은 어떤 미국 웹사이트를 접속하게 된다면 어느 정도 시간이 흘러야 웹페이지가 로딩되는 현상이 발생한다.

이러한 문제처럼 **거리가 길어질수록 이에 비례하여 요청 / 응답의 속도가 느려지기 때문에** 이를 개선하고자 전 세계 곳곳에 여러 CDN 서버를 분산하여 빠르게 파일을 제공할 수 있는 시스템이다.

### CDN 서버 종류

<img width="800" alt="image" src="https://github.com/user-attachments/assets/8fe6439e-0eca-41e8-ad44-39a5e136e462" />

- **Origin Server**: 사용자에게 제공할 원본 파일을 보관하는 서버로, CDN 서버가 요청 시 원본 파일을 가져갈 수 있는 기준점이다.
- **Edge Server:** 전 세계에 분산된 서버로, 사용자 요청이 발생하면 Origin Server로부터 파일을 가져와 캐싱하고, 이후 동일한 요청에 대해 자신과 가까운 사용자에게 빠르게 파일을 제공한다.
- **PoP(Point of Presence):** Edge Server를 관리하기 위한 지역 / 데이터 센터 단위

⇒ 전 세계에 분산된 `PoP(Point of Presence)` 를 통해 사용자는 자신에게 가장 가까운 Edge Server에 접근하여 캐시된 파일을 전달받을 수 있다.

### 어떻게 가장 가까운 Edge Server를 찾을까?

1. 사용자가 **코문철 웹사이트의 도메인**으로 접속한다.
2. 도메인의 DNS는 일반 서버의 IP가 아니라 **CDN이 제공하는 Anycast IP 주소**를 반환한다.
   1. 같은 서비스 내 모든 PoP의 IP 주소가 동일하다.
3. 사용자의 요청은 Anycast IP로 넘어가서 **BGP(Border Gateway Protocol)**를 기준으로 가장 짧고 빠른 경로를 선택한다.
   1. 이 단계에서 사용자가에 가장 가까운 **CDN PoP으로 요청이 전달**된다.
4. 해당 CDN PoP 내부 **Edge Server**에서 요청받은 파일이 존재하는지 확인하여 제공한다.
   1. 만약 Cache-Miss일 경우, Origin Server에서 파일을 가져온 후에 응답한다.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/00a281d5-ee06-4483-8b93-4b115139f8e0" />

</br>

> Anycast란?

Anycast는 들어오는 요청을 다양한 위치 또는 "노드"로 라우팅할 수 있는 네트워크 주소 지정 및 라우팅 방법이다.

네트워크 내 모든 노드가 각자의 고유한 IP를 갖는 것을 `Unicast` 라고 하는데, 이러한 방법을 사용하면 특정 노드로만 트래픽을 라우팅시키지만 DDoS, 비정상적인 트래픽에 있어 취약점이 발생할 수 있다.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/a862d8e3-9fa3-47f7-9cb7-478b7ca6f316" />

</br>

> BGP란?
> 인터넷에서 네트워크 간 경로를 결정하는 라우팅 프로토콜\*\*이며, 네트워크 속에서 특정 IP 주소로 가기 위한 최적의 경로를 선택하는 역할을 한다.

**결론**: 모든 PoP는 동일한 Anycast IP 주소를 공유하고 있으며, 이 IP는 전 세계 인터넷에 BGP를 통해 광고된다. 그 결과 사용자의 요청은 BGP 라우팅에 의해 네트워크적으로 가장 가까운 PoP로 전달되고, 해당 PoP의 Edge Server가 이를 처리한다.

### CDN의 장점

**1️⃣ 글로벌 서비스가 될 코문철은 미국에 있는 Andrew에게도 빠르게 접속 가능한 환경을 제공한다.**

| CDN이 없다면?                                                                                                         | CDN이 있다면?                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| <img width="500" alt="image" src="https://github.com/user-attachments/assets/2a7a4293-461f-4e69-aa5b-9f2423b5b13a" /> | <img width="500" alt="image" src="https://github.com/user-attachments/assets/33bd2c08-f898-4172-902b-dddc80a81941" /> |

- Singapore에서 제공하는 서비스를 New York에서 접근한다고 가정했을 때
  1. 뉴욕 → 싱가폴로 요청 및 응답 시간 지연
  2. TCP / IP 연결을 위한 Handshake 비용
  3. 클라이언트가 요청하는 Assest의 수
- Atlanta에 엣지 서버를 두어, 제공할 파일을 캐싱하고 있는 상태
  1. 위 3개의 조건에 대해 요청과 응답 속도가 현저히 빨라진다.

**2️⃣ DDoS 문제로 부터 보호**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/492b74c1-39ce-4494-a355-c9a27b78596f" />

하나의 Origin Server에서 직접 파일을 제공할 경우, 모든 요청을 단일 서버가 처리해야 하므로 부하와 장애에 취약하다.

반면 CDN을 사용하면 콘텐츠가 여러 지역의 Edge Server에 캐싱되어 사용자 요청이 분산되며, 그 결과 트래픽 집중을 완화하고 서비스의 안정성과 가용성을 향상시킬 수 있다.

**3️⃣ 가용성 향성**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/f4fb2078-7bfa-4387-a1c5-d2146f03cdb9" />

여러 PoP에 파일을 캐싱해둔다면 가까운 PoP에 오류로 인해 서비스를 제공하지 못하더라도, Origin Server보다 더 가까운 다른 PoP의 엣지 서버에 요청이 가능하여 일관된 서비스 제공이 가능하다.

## 💾 Object Storage 에 FE 빌드 파일을 저장하자.

### CDN에게 캐시할 파일을 제공해야 한다.

- CDN은 단순히 가까운 유저에게 저장된 파일을 제공해주는 역할을 하기 때문에, CDN에 저장할 파일을 제공할 `Origin Server`가 존재해야 한다.
- Origin Server는 캐시할 파일을 전달하거나 Cache-Miss가 발생했을 때, 해당 파일을 제공해줄 수 있어야 한다.

현재 코문철 서비스에서는 도커를 통해 빌드된 FE 파일을 저장하여 Nginx를 통해 서빙하고 있다.

그렇다면 빌드된 FE 파일을 Nginx가 아닌 CDN에게 전달하여 **애플리케이션 서버가 `Origin Server` 역할**을 해줄 수 있지 않을까?

### 예상되는 문제점

1. 애플리케이션 서버는 서비스 로직을 처리하기 위해 존재한다.
2. 만약 정적 파일 요청 혹은 Cache Miss로 인한 요청이 겹친다면 서버의 트래픽이 급증한다.
3. 서버가 다운되어 파일을 제공할 수 없다면 CDN 또한 제대로 동작하기 어렵다.

### 결론

- 정적 파일은 가용성과 확장성이 높은 Object Storage에 저장하고 이를 CDN의 Origin으로 사용하는 것이 더 안정적인 구조다.

## 🔗 구현해보자

**1️⃣ CI / CD에서 빌드된 파일을 Object Storage에 저장하자**

NCP에서 제공하는 bject Storage는 S3기반이라, AWS CLI를 통해 업로드가 가능한데,

```tsx
pip install awscli==1.15.85
```

1.15 버전의 `awscli`를 설치하여 버킷에 접근이 가능하다.

하지만 Github Actions에서 제공하는 Python 버전이랑 일치하지 않는다.

- **awscli 1.15.85**
  - ✅ Python **3.8 이하만 지원**
- GitHub Actions `ubuntu-latest`
  - ❌ 기본 Python **3.10 / 3.11**

이를 위해 `awscli`를 설치하기 전에

```tsx
- name: Setup Python
  uses: actions/setup-python@v5
  with:
    python-version: "3.8"
```

를 먼저 설치한 후, 원하는 Bucket으로 빌드된 파일을 업로드한다.

파일을 저장할 때, `cache-control` 옵션을 통해 해당 파일의 캐싱 옵션을 설정할 수 있으며 옵션 값은 `HTTP` 헤더의 값을 따른다. ([MDN_Cache-Control](https://developer.mozilla.org/ko/docs/Web/HTTP/Reference/Headers/Cache-Control))

```
aws s3 sync frontend/dist/ s3://${{ secrets.NCP_BUCKET }}/${{ secrets.NCP_BUCKET_ROOT }} \
  --endpoint-url ${{ secrets.NCP_ENDPOINT }} \
  --exclude "*" \
  --include "index.html" \
  --acl public-read \
  --cache-control "no-cache, no-store, must-revalidate"
```

<img width="800" alt="image" src="https://github.com/user-attachments/assets/d572ea6a-b7cf-4be2-bdf1-8e2f0d8f72b8" />

파일을 빌드하면 `index.html` 는 진입점이기 때문에 항상 동일한 파일명을 갖는다.

CDN 입장에서는 파일명이 동일하기 때문에 파일 내용의 변경 여부를 파악하기 어려우며 최신 파일이 아닌 과거에 캐싱된 파일을 계속 서빙될 수 있는 문제가 존재한다.

그렇기 때문에 캐싱하지 않는다는 옵션을 추가하여 파일을 저장한다.

- `no-cache`: 캐시된 복사본을 사용자에게 보여주기 이전에, 재검증을 위한 요청을 원 서버로 보내도록 강제합니다.
- `no-store`:캐시는 클라이언트 요청 혹은 서버 응답에 관해서 어떤 것도 저장해서는 안됩니다.
- `must-revalidate` :캐시는 사용하기 이전에 기존 리소스의 상태를 반드시 확인해야 하며 만료된 리소스는 사용되어서는 안됩니다.

```
aws s3 sync frontend/dist/ s3://${{ secrets.NCP_BUCKET }}/${{ secrets.NCP_BUCKET_ROOT }} \
  --endpoint-url ${{ secrets.NCP_ENDPOINT }} \
  --exclude "index.html" \
  --delete \
  --acl public-read \
  --cache-control "public max-age=31536000, immutable"
```

<img width="800" alt="image" src="https://github.com/user-attachments/assets/0030d1f6-2381-41c0-929f-566d5c4eb180" />

반면, `assets` , `script`와 같은 파일은 오랜 기간동안 변화하지 않거나 변화된 파일에 대해서는 파일명이 해싱되어 저장된다. 그렇기 때문에, 오랜 기간 변화하지 않는 파일은 그대로 캐싱을, 변화된 파일은 감지하여 원본으로 요청을 바로 보낼 수 있다.

- `public` :응답이 어떤 캐시에 의해서든 캐시된다는 것을 나타냅니다
- `max-age` : 리소스가 최신 상태라고 판단할 최대 시간을 지정합니다. `Expires`에 반해, 이 디렉티브는 요청 시간과 관련이 있습니다.
- `immutable`: 해당 리소스는 변하지 않는다고 명시하며 새로고침 시에도 기존의 데이터를 사용한다.

다만 Chrome은 immutable을 지원하지 않으며 Firefox나 Safari에서는 지원한다.

**2️⃣ CDN을 생성하여 빌드 파일을 서빙한다.**

1. Object Storage에 경로를 `/index.html`에 저장하고 CDN에서 원본 경로를 비워둔다음 `{cdn_domain.com}/` 으로 접근해도 ACCESS_DENIED 에러 발생

<img width="800" alt="image" src="https://github.com/user-attachments/assets/58641df4-289d-4eed-b7b9-2185b13b906f" />

2. Object Storage 경로를 `/cmc/index.html`에 저장하고 CDN 원본 경로를 `/cmc`로 설정하여 `{cdn_domain.com}/` 으로 접근해도 ACCESS_DENIED 에러 발생
3. Object Storage 경로를 `/cmc/index.html` 에 저장하고 CDN 원본 경로를 비워둔 후, `{cdn_domain.com}/cmc` 으로 접근하면 찾을 수 없다고 뜸
4. Object Storage 경로를 `/cmc/index.html` 에 저장하고 CDN 원본 경로 `/cmc/index.html` 로 설정한 후, `{cdn_domain.com}` 으로 접근하면 ACCESS_DENIED 에러 발생

한 번 설정한 후 CDN을 배포할 때마다 30분은 걸려서 Global Edge 서비스를 이용하기로 결정하였다

동일하게 원본 저장소를 Object Storage로 설정하고 CDN과 다르게 서빙할 Region을 선택할 수 있었다.

**3️⃣ Cache Rule 부여**

기본적으로 Object Storage에 있는 파일을 그대로 CDN을 통해 제공하기 때문에 `/` 으로 접속했을 때, 정상적인 메인페이지가 나올 것이라 생각했던 예상과 다르게 접근이 불가하다.

실질적으로는 `/` 이 아닌 `/index.html` 로 접근해야 해당 파일을 제대로 제공할 수 있기 때문이다.

이에 대해 `Cache Rule`을 추가하여 `/`로 들어왔을 때 `/index.html`로 rewrite가 가능하다.

- **Debugging 1**

하지만 현재 우리가 제공하고 싶은 파일은 SPA 어플리케이션이기 때문에 `index.html` 내부에 라우팅과 관련된 로직이 모두 포함되어있다. 문제는 **URL 경로가 라우팅인지, 정적파일 서빙인지 CDN은 제대로 파악하기 어렵다는 것**이다.

예를 들어, `/` ⇒ `/index.html`을 잘 보여주는데, `/path` 를 요청하면 이게 `/path` 페이지를 원하는 지? `/path` 경로의 파일을 요청하는 지 알기 어렵다는 것이다. 그렇기에 `/tutorial/team-select` 페이지에 접근해서 새로고침하면 에러가 발생한다.

- **Debugging 2**

이에 대해서 `/*` ⇒ `/index.html` 로 설정해주었다. 이 말은 어쨌든 `/` 하위의 모든 요청에 대해 모두 `index.html` 을 제공하라는 의미이다.

이렇게 설정한 이유는 다음과 같은 흐름을 기대한다.

1. `/tutorial/team-select`를 요청
2. Cache Rule에 의해 `index.html`을 제공
3. `index.html` 내부에서 해당 URL에 대한 Routing을 처리한다.

이렇게 설정하니 갑자기 `/` 페이지도 아무 것도 안보이기 시작한다. 개발자 도구를 살펴보니 다음과 같은 에러가 발생하였다.

```ts
Failed to load module script: Expected a JavaScript-or-Wasm module script but the server responded with a MIME type of "text/html". Strict MIME type checking is enforced for module scripts per HTML spec.\
```

한 가지 잊고 있었던 것은 CDN으로부터 제공받는 파일이 index.html이 아닌 .js, .css 등 다양한 Assets들과 Script 파일들이 존재한다는 것이다. 이에 대한 요청또한 모두 다 index.html을 제공하려고 하다보니 요청한 파일과 응답받은 파일의 형식이 달라 에러가 발생한 것이다.

- **Debugging 3**

그렇다면 해당 파일들에 대해 룰을 추가하여 제외를 시켜줘야 한다고 생각하였다.

현재 NCP Global Edeg에서 룰을 추가할 수 있는 방법은 총 3가지이다.

- Directory: 폴더 경로
- File Extension: 파일 확장자
- Advanced: 폴더 경로 + 파일 확장자

이에 대해 Object Storage에 저장된 폴더나 특정 확장자들은 그대로 서빙하며 그 외의 요청들에 대해서는 전부 index.html을 제공하도록 수정해주었다.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/4fda1692-86e1-4543-a2b1-db3f7d60a807" />

최종적으로 다음과 같이 설계하였다.

1. 메인 페이지는 `index.html`로 접근한다.
2. 파일확장자 요청은 그대로 object storage에서 제공한다.
3. 페이지 라우팅이 필요한 요청은 `index.html`로 보낸다.
4. 나머지 찾지 못한 모든 요청에 대해서도 `index.html`로 보낸다
   1. 만약 페이지 라우팅이 없는 URL에 대해서도 Object Storage에서 파일을 찾지 못했다는 에러 페이지가 아닌 SPA 어플리케이션에서 제공하는 Not Found 에러 페이지를 반환하기 위해

**4️⃣ API 요청 경로 변경**

이제 우리 서비스에서는 두 가지 도메인을 사용하고 있다.

- CDN 도메인
- 애플리케이션 도메인

기존에는 애플리케이션 도메인에서 Nginx를 통해 `/` 요청으로 들어오면 정적 파일 서빙을, `/api`로 요청이 들어오면 백엔드 서버로 요청을 보내주었다. 하지만 이제 정적 파일 서빙은 CDN을 통해 보내주기 때문에, Nginx에서는 요청을 받아 백엔드 서버로 요청을 보내주기만 하면 된다.

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/cb122d5d-f7f8-4f09-bf70-2f564d14ea60" />

- **Debugging 1**

쿠키가 정상적으로 저장되지 않는 문제가 발생하였다.

기존에는 같은 도메인에 해당하였기 때문에 다음과 같이 쿠키를 설정해주었다.

```tsx
secure: true;
sameSite: lax;
```

하지만 `lax`의 경우, 사용자가 직접 의도적으로 이동하는 경우에만 Cross Site 를 허용하고 그 외에는 쿠키를 허용하지 않는다. 이에 대해 도메인이 다른 두 경로에서 쿠키를 주고 받기 위해 `sameSite=None` 으로 설정하여 쿠키를 수신하였다.

추가로 [`Samesite: none` 은 `secure`가 있는 상태에서만 가능](https://developers.google.com/search/blog/2020/01/get-ready-for-new-samesitenone-secure)하기 때문에 HTTPS가 안되는 로컬 환경에서는 SameSite를 다시 lax 혹은 strict로 설정해주도록 로직을 작성하였다.

## Ref

https://docs.tosspayments.com/resources/glossary/cdn

https://www.cloudflare.com/ko-kr/learning/cdn/performance/

https://www.youtube.com/watch?v=RI9np1LWzqw
