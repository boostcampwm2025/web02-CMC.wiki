## 배경 지식

- **도커 :** 컨테이너 기반의 애플리케이션 배포 기술
- **이미지 (Image):** 컨테이너 실행에 필요한 파일 및 설정이 포함된 패키지
    
    ```bash
    # Docker 이미지 빌드
    docker build -t cmc:latest .
    ```
    
- **컨테이너 (Container):** 이미지를 기반으로 실행된 독립적인 애플리케이션 인스턴스
    
    ```bash
    # Docker 컨테이너 실행
    docker run -d --name cmc cmc:latest
    ```
    
- **허브 (Hub):** Docker 이미지 저장소 (Docker Hub, Private Registry 등)

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/d68c896e-5547-4a7e-b917-6c6bc918557b" />

<br>

## 🏷️ 도커 이미지 태그

Docker 이미지는 name + tag 형태로 관리된다.

```bash
docker build -t [이름]:[태그] .
```

같은 이미지에 서로 다른 태그를 부여하여 버전 관리가 가능하다.

---

### 태그는 왜 사용할까?

**버전 관리** 

- 버전 별로 이미지를 관리할 수 있다.
- 문제 발생 시 롤백이 용이하다.
- 배포 이력을 추적할 수 있다.

**운영 안정성**

- 실수로 잘못된 버전 배포 방지
- 실행 중인 서비스의 정확한 버전 식별 가능

**협업 효율성**

- 팀원 간 특정 버전을 공유하는 것이 용이하다.
- 환경 별로 버전을 관리할
- 개발& 운영 환경을 구분할 수 있다.

---

### **태깅 전략**

태그가 중요하다는 걸 알게 되었는데, 그래서 어떻게 태그를 지정하면 되는걸까?

1️⃣ **latest 태그** 

항상 최신 버전을 가리키며, 개발 환경에서 유용한다. 

다만 명시적이지 않기 때문에 운영 환경에서는 신뢰성 문제가 발생할 수 있다. 

```tsx
docker tag cmc:latest
```

2️⃣ **버전 태그**

명시적으로 버전을 관리할 수 있어서 프로덕션 환경에 적합하다. 

```tsx
docker tag cmc:v1.0.0
```

3️⃣ **Git Commit Hash**

특정 커밋과 이미지를 1:1로 매핑하여, CI/CD 파이프라인에서 디버깅 및 추적에 유리하다. 

다만 사람이 버전 의미를 직관적으로 이해하기 어렵다. 또 커밋마다 빌드를 할건 아니기 때문에 굳이..

```
docker tag cmc:5g218ef
```

---

### 태깅 자동화

태그를 지정하지 않으면 `latest` 태그만 계속 생성된다. 따라서 우리는 의미있는 태그와 버전 관리가 필요하다. 

매번 수동으로 태깅을 할 수는 없는데 어떻게 자동화를 하면 될까?

**1️⃣ Git HEAD 해시 기반 태깅**

Git 커밋 해시를 Docker 이미지 태그로 사용하는 방식이다. 자동화는 쉽다는 장점이 있다.

💥 다만, 커밋해시는 사람이 읽기에 가독성이 떨어진다. 또한 Docker anti-pattern 문서에서 언급되었는데,  운영자는 Git 저장소의 상태를 알 필요 없이 현재 Docker 이미지가 배포 가능한지만 판단할 수 있어야 한다. 
Git 해시 기반 태깅은 동일한 이미지를 다시 얻기 위해 Git 기준 재빌드를 유도할 수 있어, 한 번 빌드한 이미지를 그대로 배포한다는 원칙에 어긋날 수 있다. 
> [Docker Anti Patterns](https://codefresh.io/blog/docker-anti-patterns/)


**2️⃣ 시멘틱 버저닝**

소프트웨어 버전을 체계적으로 관리하기 위한 규칙이다. 

배포 버전의 의미를 직관적으로 파악할 수 있고, 릴리즈 이력 관리 및 롤백 기준을 명확히 할 수 있다. 

⭐ 결론적으로… Docker anti-pattern에 해당하지 않으며, 팀 컨벤션으로 Semantic Versioning을 도입하기로 결정함에 따라 Git 해시 기반 태깅 대신 **Semantic Versioning 기반 태깅 전략**을 사용한다.

---

### 태깅 자동화 설계

> 하지만 우리는 CI/CD를 사용하고 있는데 CI/CD가 버전을 어떻게 알고 태깅을 할 수 있을까?
> 
- PR에 다음 라벨 중 하나를 부착한다.
    - `release:major`
    - `release:minor`
    - `release:patch`
- PR이 `release` 브랜치로 merge되면 GitHub Actions가 실행된다.
- Actions는 PR 라벨을 읽어 버전 증가 타입을 결정한다.
- 기존 Git tag 중 최신 시멘틱 버저닝(`git tag`)을 기준으로 다음 버전을 계산한다.
- 계산된 버전으로 Git tag를 업데이트하고, 동일한 값을 Docker image tag로 사용해 이미지를 빌드 및 배포한다.

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/f3e7a5e8-4755-43ee-bf00-059d07406089" />

## 적용
| 도커 태깅 | git tag & release |
|--|--|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/c4c6bd97-7591-4317-9ac9-f2fee43205ba" />| <img width="500" alt="image" src="https://github.com/user-attachments/assets/b042d222-92a8-4e71-9fd0-c7fbce1913a5" /> |











































































































































