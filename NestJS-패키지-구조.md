

## 🚨문제 상황



우리 코문철의 `battleService`가 1570줄이었다면 믿을 수 있겠습니까?

타이머 관리, 상태 전이, 결과 계산, DB 접근, 소켓 브로드캐스트 등 배틀과 관련된 대부분의 책임이 단일 서비스에 집중되어 있었다.

이로 인해 코드 가독성이 떨어지고, 변경 시 영향 범위를 파악하기 어려운 문제가 발생하고 있었다. ~~(🐖 뚱뚱하다 뚱뚱한..)~~

| 1570줄 | 2120줄 |
|--|--|
| <img width="500" alt="image" src="https://github.com/user-attachments/assets/ffa8e67e-1038-47fd-ba4b-5e572ff26372" /> | <img width="500" alt="image" src="https://github.com/user-attachments/assets/585b3a2f-e721-452e-9097-a5e9e8bbabb3" /> |


현재 구조를 그대로 유지하는 것은 장기적으로 유지보수 리스크가 크다고 판단했다.


## 🚧 문제 정의

BattleService를 개선하기 위해 단순히 서비스 분리를 하기에는 다음과 같은 문제가 우려되었다.

1. 단일 서비스에 지나치게 많은 책임이 집중되어 있음
2. 기능 단위로 서비스를 분리할 경우, 서비스 간 직접 참조로 인해 순환 의존성이 발생할 가능성이 큼
    - [NestJS 공식 문서](https://docs.nestjs.com/fundamentals/circular-dependency?utm_source=chatgpt.com)에서도 `forwardRef`, `ModuleRef`는 우회 방법을 제공하지만, 순환 종속성은 가능한 한 피해야 한다고 명시되어 있다.
    - 순환 참조는 발생한다는 것은 모듈 간 결합도가 과도하게 높다는 신호이며, 근본적인 설계 문제를 내포한다고 볼 수 있다.
3. 서비스를 분리한 뒤 컨트롤러에서 여러 서비스를 직접 조합할 경우, 컨트롤러의 책임과 import가 비대해질 우려가 있음
    - 컨트롤러는 요청과 응답을 담당하는 레이어로, 비즈니스 로직의 조합을 맡는 것은 역할에 맞지않다.

```mermaid
flowchart LR
  C[Controller/Gateway] --> MVP[BattleMvpService]
  C --> Tier[BattleTierService]
  C --> TL[BattleTimelineService]
  C --> TM[BattleTimerManager]
  C --> Repo[BattleRepository]
  Repo --> DB[(Prisma/Postgres)]
  C --> S[Socket Emit]

```

이 구조는 컨트롤러 비대화와 결합도 증가라는 또 다른 문제를 만든다…이를 근본적으로 개선할 수 있는 선택지를 적용해봐야한다. 

### 설계 원칙

우선 BattleService 개선 방향을 결정하기 위해 다음 원칙을 기준으로 삼았다.

- 하나의 클래스는 하나의 책임만 가져야 한다 (SRP)
- 확장은 가능하되, 기존 코드의 변경은 최소화해야 한다 (OCP)
- 구체 구현이 아닌 추상화에 의존하도록 설계해야 한다 (DIP)

✨ 즉, 책임 분리 + 단방향 의존성 유지을 목표로 한다.


## 🍽️ 고려한 선택지



### 1️⃣ 클린 아키텍처 / 헥사고날 아키텍처 도입

| 헥사고날 아키텍쳐 |
|--|
|<img width="80%"  alt="image" src="https://github.com/user-attachments/assets/7cceac6b-58fb-43f5-8208-8dd948918c74" /> |


클린 아키텍처는 도메인 중심으로 애플리케이션을 구성하고, 의존성이 항상 안쪽(도메인)으로만 향하도록 설계하는 아키텍처이다.

헥사고날 아키텍처(Ports and Adapters)는 클린 아키텍처의 개념을 구체화한 형태로,애플리케이션 코어를 중심에 두고 외부 세계(DB, API, 메시지 시스템 등)를 Adapter와 Port를 통해 연결한다. UseCase, Port, Adapter를 명확히 분리함으로써 다음과 같은 장점이 있다.

- 비즈니스 로직을 프레임워크, DB, 외부 시스템으로부터 분리할 수 있다
- 의존성 방향이 구조적으로 고정되어 순환 참조를 원천 차단할 수 있다
- 비즈니스 시나리오(UseCase) 단위로 코드 구조가 명확해진다

**이 방식을 BattleService에 적용한다면?**

- 배틀 종료, 참가, 투표 등의 흐름이 UseCase 단위로 명확히 분리된다
- 서비스 간 직접 참조 없이 단방향 의존성을 강제할 수 있다
- 비즈니스 로직을 프레임워크로부터 완전히 분리할 수 있다

**💥 그러나 동시에 다음과 같은 부담도 존재했다…**

- Layer, Port, Adapter, UseCase 등 구조적 요소가 크게 증가한다
- 기존 Controller → Service 구조와의 괴리가 커진다
- 현재 프로젝트 규모와 팀의 개발 문화에 비해 과도한 추상화와 설계 비용이 발생할 수 있다
- 하루 단위의 리팩토링으로는 안정적인 도입이 어렵다

---

### 2️⃣ Facade 패턴 도입

| 헥사고날 아키텍쳐 |
|--|
| <img width="80%" alt="image" src="https://github.com/user-attachments/assets/2b4cae9f-889a-4b8f-a4eb-74518079870f" /> |

Facade 패턴은 여러 내부 구성 요소로 이루어진 복잡한 로직을 외부에서는 하나의 단순한 진입점으로만 사용하도록 감싸는 패턴이다.

중요한 점은 Facade가 새로운 비즈니스 로직이나 레이어를 추가하는 것이 아니라, 조합과 흐름이 필요한 로직의 진입 경계를 명확히 분리하는 데 목적이 있다는 것이다.

**이 방식을 BattleService에 적용한다면?**

- NestJS의 기본 구조(Controller → Service)를 그대로 유지할 수 있다
- Controller는 BattleService 하나만 의존하게 된다
- BattleService는 오케스트레이션만 담당한다
- 타이머, 상태 전이, 결과 계산, MVP 계산 등 실제 규칙은 역할별 컴포넌트로 분리하여 위임할 수 있다

**💥 그러나 Facade 도입 시 우려되는 점도 분명 존재한다….**

- Facade가 다시 모든 책임을 끌어안아 God Object가 될 수 있다
- Facade 자체는 여전히 여러 컴포넌트에 의존한다
- 구조 개선 효과 대비 코드 수가 늘어날 수 있다

---



### 🔥 1차 선택

이번 개선의 핵심 목표는 다음과 같았다.

- 하루 단위 리팩토링으로 적용 가능해야 한다
- 비대한 BattleService를 빠르게 해소해야 한다
- 순환 의존 가능성을 낮추되, 구조 변경 리스크는 최소화해야 한다

클린 아키텍쳐는 구조적으로는 이상적이지만 이번 개선의 목적(비대한 서비스 해소, 유지보수성 개선)에 비해 도입 비용이 크다고 판단했다…Facade 패턴 기반의 점진적 분리가 현실적인 비용 대비 효과가 더 크다고 판단했다.

따라서 이번 개선에서는 **BattleService를 Facade 역할로 재정의하고, 내부 로직을 역할별 컴포넌트로 분리하는 전략**을 선택했다. 향후 필요 시 해당 컴포넌트들을 UseCase 단위로 자연스럽게 확장할 수 있게 한다.


## 💡고난 과정



### 🔄 파사드 적용을 해본 소감..

facade 패턴은 분명 단기적인 문제 해결에는 효과적이었다. 비대한 `BattleService`를 빠르게 쪼개고, Controller 비대화를 막으며, 기존 NestJS 구조를 크게 흔들지 않고도 책임을 분리할 수 있었다.

실제로 적용 직후에는 다음과 같은 개선을 얻을 수 있었다.

- BattleService 라인 수 감소 (1570 → 약 700)
- 타이머 / 계산 / 규칙 로직의 물리적 분리
- Controller → 단일 진입점 유지

```mermaid
flowchart TB
    Controller --> BattlesService
    Gateway --> BattlesService

    BattlesService --> CoreActions
    BattlesService --> CoreRules

    CoreActions --> CoreRules

    BattlesService --> RuntimeMapper
    BattlesService --> Scheduler
    BattlesService --> InfraRepo
    BattlesService --> Broadcaster

    subgraph core
        CoreRules[rules<br/>can / next / calculate]
        CoreActions[actions<br/>apply*]
    end

    subgraph runtime
        RuntimeMapper[DTO / Payload Mapper]
        Scheduler[Timer / Scheduler]
    end

    subgraph infra
        InfraRepo[Repository<br/>Prisma]
        Broadcaster[Socket Broadcaster]
    end

    subgraph entrypoints
        Controller[HTTP Controller]
        Gateway[WebSocket Gateway]
    end

```

<br>

### ⚠️ 파사드가 해결하지 못한 문제

**1️⃣ Facade 내부 책임의 성격이 서로 너무 달랐다**

Facade로 재정의된 `BattleService`는 더 이상 하나의 서비스라고 부르기 어려운 상태였다.

- 어떤 코드는 도메인 규칙에 가깝고
- 어떤 코드는 애플리케이션 흐름 제어이며
- 어떤 코드는 인프라 연동(DB, Socket) 이었다

이 책임들이 모두 `BattleService`라는 이름 아래에 다시 모이면서, 코드는 나뉘었지만, 경계는 여전히 흐릿한 상태가 되었다. Facade가 God Object를 얇게 만들었을 뿐,..

**2️⃣ runtime 레이어의 존재가 구조적 모순을 만들었다**

`runtime` 폴더에는 다음과 같은 로직이 포함되어 있었다.

- 타이머 만료 후 다음 행동 결정
- 상태 전이 트리거
- 흐름 기반 조합 로직

이 로직들은 성격상 Application Layer에 가장 가까웠지만, 실제 호출 구조에서는 다시 `BattleService`를 통해서만 접근되고 있었다.

- runtime은 application처럼 보이지만
- BattleService는 facade이면서 application이기도 하고
- core / infra와의 경계도 명확하지 않은 레이어 역할이 이름과 구조로 드러나지 않는 상태가 되었다.

그리고 application 레이어가 어차피 있다면 굳이 배틀 서비스 파사드 안에 다 넣어야하는 이유를 모르겠었다..

<br>

### 🚌 Facade에서 헥사고날로 전환

이 책임들을 하나의 `BattleService`라는 이름 아래 묶어두는 것이 과연 의도를 잘 드러내는 구조인지에 대한 고민이 생겼고,  결국 핵심 문제는 코드 분리의 문제가 아니라, 경계 표현을 명확하게 해야겠다는 생각이 들었다.

헥사고날 아키텍처는 이 요구에 가장 잘 맞는 선택지였다.

- Port / Adapter를 통해 의존성 방향이 명확해지고
- UseCase 단위로 무엇을 하는 코드인지가 이름으로 드러나며
- Facade에서 겪었던 모호함을 구조적으로 제거할 수 있었다


## 😇 개선 결과


```
src/battles/
├─ battles.controller.ts
├─ battles.gateway.ts
├─ battles.service.ts        # 타이머 / 상태전이 / 계산 / DB / emit 모두 포함
├─ battles.service.spec.ts
└─ dto/
```

```
src/battles/
├─ adapters/                 # 외부 인터페이스
│  ├─ in/                    # Controller, Gateway
│  └─ out/                   # Repository, Socket, Timer, AI
├─ application/              # 애플리케이션 흐름
│  ├─ usecases/              # 배틀 시나리오 단위 로직
│  ├─ ports/                 # In/Out Port 인터페이스
│  └─ mappers/               # DTO 변환
└─ domains/                  # 순수 도메인 로직
   ├─ services/              # Vote, MVP, Phase 등 규칙
   └─ models/                # 타입 / 상수

```

<br>

### ✅ 구조 개선 효과

- **God Service 제거** : 1,570줄 규모의 단일 Service 해소
- **의존성 방향 고정** : Controller → UseCase → Domain → Adapter
- **책임 가시화** : 코드 위치만으로 역할 구분 가능

```mermaid
graph TB
    subgraph "Battles Module (Hexagonal)"
        direction TB

        subgraph "Adapters - In"
            Controller[HTTP Controller]
            Gateway[WebSocket Gateway]
            Guard[InviteAccess Guard]
        end

        subgraph "Application"
            UseCases[Battle UseCases]
            Ports[Out Ports]
        end

        subgraph "Domain"
            Services[Domain Services]
            Models[Domain Models]
        end

        subgraph "Adapters - Out"
            Persistence[Persistence Adapter]
            State[State Adapter]
            Broadcaster[Broadcaster Adapter]
            Timer[Timer Adapter]
        end

        Controller --> UseCases
        Gateway --> UseCases
        Guard --> UseCases

        UseCases --> Services
        Services --> Models

        UseCases --> Ports
        Ports --> Persistence
        Ports --> State
        Ports --> Broadcaster
        Ports --> Timer
    end

    Persistence --> Prisma[(PostgreSQL)]
```

---

## 참고 자료

https://docs.nestjs.com/

https://penguin-dev.tistory.com/30?category=1286228

https://junho2343.github.io/posts/clean-architecture-hexagonal-architecture-with-nestjs?utm_source=chatgpt.com

https://velog.io/@hyoinkang/NestJS-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81-%EC%88%9C%ED%99%98%EC%B0%B8%EC%A1%B0-%EB%AC%B8%EC%A0%9C-%EA%B7%BC%EB%B3%B8%EC%A0%81%EC%9C%BC%EB%A1%9C-%ED%95%B4%EA%B2%B0%ED%95%98%EA%B8%B0

https://inpa.tistory.com/entry/GOF-%F0%9F%92%A0-%ED%8D%BC%EC%82%AC%EB%93%9CFacade-%ED%8C%A8%ED%84%B4-%EC%A0%9C%EB%8C%80%EB%A1%9C-%EB%B0%B0%EC%9B%8C%EB%B3%B4%EC%9E%90