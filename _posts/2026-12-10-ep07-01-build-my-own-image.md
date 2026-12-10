---
title: "EP.07.1 - Build My Own Image"
date: 2026-12-10 00:00:00 +0900
categories: [Container]
tags: [docker, dockerfile, image, build, rocky-linux]
description: "Dockerfile로 나만의 Nginx 이미지 만들기 - 첫 번째 실습"
---

## Prologue: 이제 이미지를 직접 만들어보자

지금까지는 `docker run nginx:stable`처럼 이미 만들어진 이미지를 가져다가 컨테이너를 실행했음.

EP.06에서는 Bind Mount를 사용해서 호스트의 파일을 Nginx 컨테이너에 연결해봤다.

근데 생각해보니 서비스를 배포할 때마다 호스트에 HTML 파일을 준비하고 Mount해야만 하는 건 좀 번거롭다.

**애초에 내가 만든 파일을 이미지 안에 넣어두면 되는 거 아닌가?**

그래서 이번에는 Dockerfile을 작성해서 직접 이미지를 만들어보겠음.

> 이번 편은 Dockerfile 작성부터 첫 이미지 빌드와 컨테이너 실행까지만 다룸. 레이어와 캐시는 EP.07.2에서 이어갈 예정.

### 실습 환경

| 항목 | 내용 |
|---|---|
| OS | Rocky Linux 9 |
| Docker Host | `hanju-playground` |
| Base Image | `nginx:stable` |
| 작업 디렉터리 | `/opt/ep07` |
| 생성할 이미지 | `ep07-nginx:v1` |
| 테스트 컨테이너 | `ep07-web` |
| 포트 | `127.0.0.1:8087` |

---

## 1. Docker Image와 Dockerfile

Docker Image는 컨테이너 실행에 필요한 파일, 라이브러리, 실행 설정 등을 담고 있는 패키지라고 이해하면 될 듯하다.

그리고 **Dockerfile은 그 이미지를 어떻게 만들지 정의하는 파일**임.

```text
Dockerfile + Build Context
          │
          ▼
      docker build
          │
          ▼
     Docker Image
          │
          ▼
      docker run
          │
          ▼
      Container
```

`docker run`이 이미 만들어진 이미지에서 컨테이너를 실행하는 명령이라면, `docker build`는 Dockerfile을 읽어서 이미지를 만드는 명령이다.

중요한 건 **이미지 생성(Build)**과 **컨테이너 실행(Run)**은 서로 다른 단계라는 점.

---

## 2. 실습 준비

### 2.1 작업 디렉터리 생성

```bash
mkdir -p /opt/ep07
cd /opt/ep07
pwd
```

이번에는 기존 `nginx-test`, `ep06-bind` 컨테이너를 건드리지 않고 새로운 이미지를 만든다.

### 2.2 Nginx에서 보여줄 HTML 파일 생성

```bash
cat > index.html <<'EOF_HTML'
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>EP.07 Dockerfile</title>
</head>
<body>
  <h1>EP.07 - My First Docker Image</h1>
  <p>This page was packaged into a Docker image.</p>
</body>
</html>
EOF_HTML

cat index.html
```

EP.06의 Bind Mount와 달리, 이번에는 **빌드 시점에 이 파일을 이미지 내부로 복사**할 예정임.

### 2.3 Dockerfile 작성

파일 이름은 확장자 없이 정확히 `Dockerfile`로 지정한다.

```bash
cat > Dockerfile <<'EOF_DOCKERFILE'
FROM nginx:stable

LABEL org.opencontainers.image.title="EP.07 Nginx"

WORKDIR /usr/share/nginx/html

COPY index.html ./index.html

RUN printf 'Built by Dockerfile in EP.07\n' > /etc/ep07-build-info

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
EOF_DOCKERFILE

cat Dockerfile
```

Dockerfile에 들어간 명령들을 정리하면 다음과 같음.

| 명령어 | 역할 |
|---|---|
| `FROM` | 어떤 이미지를 기반으로 만들지 지정 |
| `LABEL` | 이미지에 메타데이터 추가 |
| `WORKDIR` | 이후 명령이 사용할 작업 디렉터리 지정 |
| `COPY` | 빌드 컨텍스트의 파일을 이미지 안으로 복사 |
| `RUN` | **이미지를 빌드할 때** 명령 실행 |
| `EXPOSE` | 컨테이너가 사용할 포트를 문서화 |
| `CMD` | **컨테이너를 시작할 때** 실행할 기본 명령 지정 |

여기서 특히 헷갈리는 게 `RUN`과 `CMD`임.

- `RUN`은 **이미지 빌드 시점**에 실행된다. 위 예제에서는 `/etc/ep07-build-info` 파일을 이미지에 만든다.
- `CMD`는 **컨테이너 실행 시점**에 사용된다. 위 예제에서는 Nginx를 포그라운드로 실행한다.

참고로 `nginx:stable` 이미지에도 기본 실행 명령이 이미 정의되어 있다. 위 `CMD`는 동작을 이해하기 위해 명시적으로 작성했음.

또 `EXPOSE 80`만 썼다고 호스트에서 80번 포트가 열리는 건 아님. 실제 포트 게시에는 `docker run -p`가 필요하다.

### 2.4 .dockerignore 작성

```bash
cat > .dockerignore <<'EOF_IGNORE'
.git
*.log
.env
.DS_Store
EOF_IGNORE

ls -la
```

`.dockerignore`는 Docker 빌드에 불필요한 파일을 Build Context에서 제외하는 역할을 한다.

Git 저장소나 로그를 쓸데없이 빌드에 포함하지 않기 위해 사용하는 것. 특히 비밀번호나 API Key 같은 민감한 값을 이미지에 넣는 건 피해야 함.

---

## 3. 내 첫 Docker Image 빌드

```bash
docker build -t ep07-nginx:v1 .
```

여기서 옵션을 보면:

- `-t ep07-nginx:v1`: 생성할 이미지의 이름과 태그를 지정함.
- `.`: 현재 디렉터리(`/opt/ep07`)를 Build Context로 사용한다는 의미.

빌드 로그에서 Dockerfile의 `FROM`, `COPY`, `RUN` 등이 처리되는 과정을 볼 수 있다. 환경에 따라 로그 형태는 다를 수 있음.

빌드가 끝났으면 이미지가 생겼는지 확인.

```bash
docker image ls ep07-nginx
```

**예상 결과 예시**

```text
REPOSITORY   TAG   IMAGE ID       CREATED         SIZE
ep07-nginx   v1    <생성된 ID>    <생성 시각>    <이미지 크기>
```

여기서 만든 건 컨테이너가 아니라 **이미지**임. 아직 Nginx 서비스는 실행되지 않았다.

---

## 4. 내가 만든 이미지로 컨테이너 실행

```bash
docker run -d \
  --name ep07-web \
  -p 127.0.0.1:8087:80 \
  ep07-nginx:v1
```

기존 실습 컨테이너와 포트가 겹치지 않도록 `8087`을 사용했다.

### 4.1 HTTP 응답 확인

```bash
curl http://127.0.0.1:8087
```

**예상 결과에 포함되어야 할 내용**

```html
<h1>EP.07 - My First Docker Image</h1>
<p>This page was packaged into a Docker image.</p>
```

### 4.2 이미지 빌드 단계에서 만든 파일 확인

```bash
docker exec ep07-web cat /etc/ep07-build-info
```

**예상 결과**

```text
Built by Dockerfile in EP.07
```

컨테이너를 실행하고 나서 별도로 이 파일을 만들지 않았는데도 존재한다.

왜냐하면 Dockerfile의 `RUN` 명령으로 **이미지를 빌드할 때 이미 만들어졌기 때문**임.

### 4.3 Mount 없이 HTML이 존재하는지 확인

```bash
docker exec ep07-web cat /usr/share/nginx/html/index.html

docker inspect ep07-web | grep -A 5 '"Mounts"'
```

이번에는 Bind Mount 옵션을 지정하지 않았다. 따라서 웹 페이지는 호스트 경로를 연결해서 읽는 게 아니라 **이미지에 포함된 HTML 파일**을 사용하는 것.

> 이전 EP.06에서 확인한 Bind Mount는 호스트 파일을 컨테이너에서 직접 사용한다. 반면 이번 `COPY`는 빌드 시점에 파일을 이미지에 포함시킨다.

---

## Review

이번에는 `nginx:stable` 이미지를 그대로 실행하는 대신, Dockerfile을 직접 작성해서 나만의 이미지를 만들어봤음.

`FROM`으로 기본 이미지를 정하고, `COPY`로 HTML을 이미지에 포함시킨 뒤 `docker build`로 빌드하고 `docker run`으로 실행했다.

특히 **`RUN`은 빌드할 때, `CMD`는 컨테이너 시작할 때** 적용된다는 점이 중요함. 그리고 `EXPOSE`는 포트를 설명할 뿐, 실제 호스트 포트 연결에는 `-p`가 필요하다.

**Next Quest: EP.07.2 - Image Layers & Rebuild**

다음에는 레이어와 빌드 캐시를 확인하고, HTML을 수정했을 때 기존 컨테이너와 새 컨테이너가 어떻게 다른지 실험해보겠음.

---

### Reference

- [Docker Docs - Dockerfile overview](https://docs.docker.com/build/concepts/dockerfile/)
- [Docker Docs - Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker Docs - Build context](https://docs.docker.com/build/concepts/context/)
