---
title: "EP.06.2 - The Data Must Survive (Docker Named Volume)"
date: 2026-12-07 00:00:00 +0900
categories: [Container]
tags: [docker, container, storage, named-volume, persistence, rocky-linux]
description: "Docker Named Volume을 생성하고 Nginx 컨테이너를 삭제·재생성하면서 데이터 유지 여부를 확인하는 실습 기록"
---

## 일주일 공백
장염 땜에 죽다가 겨우 살아났다.. 회사도 이틀 안나갔

## 컨테이너는 사라져도 데이터는 남아야 함

지난 [EP.06.1]({{ '/posts/docker-storage-writable-layer-bind-mount/' | relative_url }})에서는 **Writable Layer**와 **Bind Mount**를 공부했음.

- 컨테이너를 `stop` 후 `start`하면 Writable Layer에 생성한 파일은 그대로 유지됨.
- `docker rm`으로 컨테이너를 삭제하면 Writable Layer도 함께 사라짐.
- Bind Mount를 사용하면 컨테이너가 삭제되어도 호스트 디렉터리의 파일은 유지됨.

그럼 이런 궁금증이 생김.

> 호스트 디렉터리를 직접 지정하지 않고도 데이터를 유지할 수 있을까?

Docker에는 컨테이너와 별도로 데이터를 보관하는 **Volume** 기능이 있음.
그중 사용자가 이름을 지정해 관리하는 것이 **Named Volume**임.

이번에는 Named Volume을 직접 생성하고, Nginx 컨테이너를 삭제한 뒤 같은 Volume을 다시 연결하는 실습을 진행해 볼 예정임.

---

## 1. Docker Named Volume이란?

Docker Volume은 컨테이너의 Writable Layer와 분리된 저장 공간임.

**Named Volume**은 사용자가 직접 이름을 지정하여 생성하거나 참조하는 Volume을 의미함.

```text
Rocky Linux Host (Docker Engine)
│
├── Nginx Container: ep06-volume
│   ├── Read-only Image Layers
│   ├── Writable Layer                 ← 컨테이너 삭제 시 제거
│   └── /usr/share/nginx/html
│                │
│                │ Volume Mount
│                ▼
└── Docker Volume: ep06-nginx-data     ← 컨테이너와 별도로 관리
    └── index.html
```

핵심은 **컨테이너와 데이터의 수명이 서로 다르다는 점**임.

| 동작 | Named Volume의 데이터 |
|---|---|
| `docker stop` | 유지됨 |
| `docker start` | 유지됨 |
| `docker rm` | 유지됨 |
| 같은 Volume을 연결해 새 컨테이너 생성 | 기존 데이터 재사용 가능 |
| `docker volume rm` | Volume과 저장 데이터 삭제됨 |

단, 같은 Docker 호스트에 해당 Volume이 남아 있을 때 데이터가 유지되는 것임.
호스트 디스크 장애나 Volume 삭제까지 보호해 주는 기능은 아니므로, 중요한 데이터라면 별도 백업이 필요함.

---

## 2. 실습 환경

지난 실습에서 사용했던 Rocky Linux VM을 기준으로 진행함.

| 항목 | 내용 |
|---|---|
| OS | Rocky Linux 9.8 |
| Docker Host | `hanju-playground` |
| Image | `nginx:stable` |
| Container | `ep06-volume` |
| Named Volume | `ep06-nginx-data` |
| Port | `127.0.0.1:8087:80` |

기존 실습 컨테이너인 `nginx-test`, `nginx-test2`, `ep06-bind`와 충돌하지 않도록 별도 이름과 포트를 사용함.

> **참고:** 아래 명령어의 실행 결과는 **예상 출력**임. 실제 실습 후 달라지는 값은 실행 결과에 맞춰 수정할 예정임.

---

## 3. 실습 ① Named Volume 생성하기

### STEP 1. 현재 Volume 목록 확인

```bash
docker volume ls
```

`docker volume ls`로 Docker가 관리하는 Volume 목록을 확인할 수 있음.

### STEP 2. Named Volume 생성

```bash
docker volume create ep06-nginx-data
```

예상 출력:

```text
ep06-nginx-data
```

생성한 Volume만 필터링하여 다시 조회함.

```bash
docker volume ls --filter name=ep06-nginx-data
```

예상 출력:

```text
DRIVER    VOLUME NAME
local     ep06-nginx-data
```

드라이버를 따로 지정하지 않았으므로 일반적으로 기본 `local` 드라이버가 사용됨.

### STEP 3. Volume 상세 정보 확인

```bash
docker volume inspect ep06-nginx-data
```

확인할 주요 항목은 다음과 같음.

| 항목 | 의미 |
|---|---|
| `Name` | Volume 이름 |
| `Driver` | 사용 중인 Volume 드라이버 |
| `Mountpoint` | 호스트에서 실제 데이터가 저장되는 경로 |
| `Scope` | 드라이버가 관리하는 범위 |

`Mountpoint`만 별도로 확인하는 명령어도 있음.

```bash
docker volume inspect ep06-nginx-data --format '{{.Mountpoint}}'
```

일반적인 Rootful Docker Engine에서는 `/var/lib/docker/volumes/.../_data` 형태로 조회될 수 있음.
다만 Rootless Docker 여부 및 Docker 설정에 따라 실제 경로는 달라질 수 있음.

**Bind Mount와 달리 호스트의 디렉터리를 직접 지정할 필요가 없다는 점**이 특징임.
데이터를 확인하거나 변경할 때는 Volume을 연결한 컨테이너를 사용하는 방식을 권장함.

---

## 4. 실습 ② Named Volume을 Nginx에 연결하기

생성한 Volume을 Nginx의 웹 문서 디렉터리인 `/usr/share/nginx/html`에 연결해 봄.

```bash
docker run -d \
  --name ep06-volume \
  -p 127.0.0.1:8087:80 \
  --mount type=volume,source=ep06-nginx-data,target=/usr/share/nginx/html \
  nginx:stable
```

이번에는 EP.06.1에서 사용했던 `-v` 대신 `--mount` 옵션을 사용함.

```text
--mount type=volume,source=ep06-nginx-data,target=/usr/share/nginx/html
         └─ 종류 ┘       └─ Volume 이름 ─┘       └─ 컨테이너 경로 ─┘
```

| 옵션 | 의미 |
|---|---|
| `type=volume` | Docker Volume 사용 |
| `source=ep06-nginx-data` | 연결할 Named Volume 이름 |
| `target=/usr/share/nginx/html` | 컨테이너 내부 Mount 경로 |
| `-p 127.0.0.1:8087:80` | 호스트 로컬 주소의 8087 포트로 접근하도록 설정 |

컨테이너가 정상 실행되었는지 확인함.

```bash
docker ps --filter name=ep06-volume
curl http://127.0.0.1:8087
```

최초 실행 시 Nginx 기본 HTML 페이지가 표시될 수 있음.

여기서 알아둘 점이 하나 있음.
**비어 있는 Volume을 이미지의 기존 파일이 있는 경로에 처음 연결하면, Docker가 해당 파일을 Volume에 복사하는 동작이 기본적으로 발생할 수 있음.**

따라서 처음 생성한 Named Volume을 연결했어도 Nginx의 기본 `index.html`이 보일 수 있음.

반면 이미 데이터가 들어 있는 Volume을 연결하면 기존 데이터가 사용되고, 이미지 내부의 같은 경로에 있던 파일은 Mount에 의해 가려짐.

---

## 5. 실습 ③ Named Volume에 데이터 저장하기

이번에는 Nginx의 `index.html`을 직접 수정해 봄.

```bash
docker exec ep06-volume sh -c \
  'printf "%s\n" "<h1>EP.06.2 Named Volume Test</h1>" > /usr/share/nginx/html/index.html'

curl http://127.0.0.1:8087
```

예상 출력:

```html
<h1>EP.06.2 Named Volume Test</h1>
```

파일은 컨테이너 내부에서 수정했지만, `/usr/share/nginx/html`에 Volume이 Mount되어 있으므로 실제 내용은 **`ep06-nginx-data`에 저장됨.**

Mount 설정도 확인해 봄.

```bash
docker inspect ep06-volume --format '{{json .Mounts}}'
```

출력에서 확인할 값:

```text
Type: volume
Name: ep06-nginx-data
Destination: /usr/share/nginx/html
```

즉, 컨테이너 안에서 작업하더라도 파일은 Writable Layer가 아닌 Named Volume에 저장되는 구조임.

---

## 6. 실습 ④ 컨테이너 삭제 후 데이터 확인

이번 글에서 가장 중요한 실습임.

### STEP 1. 컨테이너 삭제

> 아래 명령어는 **이번 실습용 `ep06-volume` 컨테이너만 삭제함.** 기존 다른 컨테이너에는 영향을 주지 않음.

```bash
docker rm -f ep06-volume
```

컨테이너 삭제 후 Named Volume이 남아 있는지 확인함.

```bash
docker volume ls --filter name=ep06-nginx-data
```

예상 결과: `ep06-nginx-data`가 그대로 조회됨.

### STEP 2. 같은 Volume으로 새 컨테이너 생성

```bash
docker run -d \
  --name ep06-volume \
  -p 127.0.0.1:8087:80 \
  --mount type=volume,source=ep06-nginx-data,target=/usr/share/nginx/html \
  nginx:stable
```

이제 다시 Nginx에 접근함.

```bash
curl http://127.0.0.1:8087
```

예상 출력:

```html
<h1>EP.06.2 Named Volume Test</h1>
```

컨테이너를 삭제하고 새로 생성했는데도 이전 HTML 파일을 그대로 읽을 것으로 예상됨.

**새 컨테이너를 생성했지만 Named Volume은 삭제하지 않았고, 기존 Volume을 다시 연결했기 때문임.**

EP.06.1의 Writable Layer와 가장 큰 차이점이 바로 이 부분임.

---

## 7. Bind Mount vs Named Volume

| 구분 | Bind Mount | Named Volume |
|---|---|---|
| 저장 위치 지정 | 호스트 경로 직접 지정 | Docker Volume 이름 지정 |
| 관리 주체 | 주로 사용자/호스트 | Docker Engine |
| 컨테이너 삭제 후 데이터 | 유지됨 | 유지됨 |
| 호스트에서 파일 수정 | 비교적 쉬움 | 직접 수정은 권장하지 않음 |
| 대표 용도 | 소스 코드, 설정 파일 연결 | DB 데이터 등 지속적으로 보관할 데이터 |
| 다른 호스트로 이전 | 호스트 파일 복사·동기화 필요 | 백업/복원, 별도 드라이버 등 필요 |

Named Volume이 무조건 Bind Mount보다 좋은 것은 아님.

- 개발 중 호스트 소스 파일을 컨테이너와 바로 공유하려면 **Bind Mount**가 편리함.
- 컨테이너의 수명과 데이터 저장 공간을 분리하려면 **Named Volume**이 적합함.

다만 기본 `local` 드라이버를 사용하는 Named Volume은 **Docker 호스트에 종속됨.**
Volume 이름을 만들었다고 해서 다른 호스트로 데이터가 자동 복제되는 것은 아님.

그리고 Rocky Linux의 SELinux도 고려해야 함.
이전 글에서 Bind Mount에 사용했던 `:Z`는 호스트 경로의 SELinux 레이블 처리에 사용하는 옵션임.
Docker가 자체 관리하는 Named Volume에서는 해당 옵션을 그대로 붙일 필요가 없음.

---

## 8. Named Volume은 언제 삭제될까?

Named Volume은 컨테이너를 삭제해도 남지만, **Volume 자체를 삭제하면 저장된 데이터도 제거됨.**

실습 종료 후에는 다음 명령어로 정리할 수 있음.

```bash
# 이번 실습용 컨테이너만 삭제
docker rm -f ep06-volume

# 데이터가 더 이상 필요하지 않을 때만 실행
# 주의: 저장된 데이터도 삭제됨
docker volume rm ep06-nginx-data
```

해당 Volume을 다른 컨테이너가 사용 중이라면 Docker가 삭제를 거부할 수 있음.

`docker volume prune`처럼 사용하지 않는 Volume을 일괄 제거하는 명령어는 더욱 주의해야 함.
운영 환경에서 필요한 데이터가 함께 삭제될 수 있기 때문임.

> **Named Volume은 데이터 지속성을 위한 기능이지 백업 기능이 아님.** 중요한 데이터라면 삭제 전 백업 여부를 반드시 확인해야 함.

---

## Review

이번 실습에서 확인하려는 핵심 내용은 다음과 같음.

1. **Named Volume**은 Docker가 이름으로 관리하는 별도의 저장 공간임.
2. 컨테이너를 삭제해도 Named Volume이 남아 있으면 데이터는 유지됨.
3. 새로운 컨테이너에 기존 Volume을 연결하면 저장된 데이터를 다시 사용할 수 있음.
4. Bind Mount는 호스트 경로를 직접 지정하지만, Named Volume은 Docker가 저장 경로를 관리함.
5. Named Volume을 사용하더라도 백업이나 다른 서버로의 복제가 자동으로 이루어지는 것은 아님.

VM에서는 OS 디스크와 데이터 디스크를 분리해서 관리했음.
Docker에서는 그와 비슷하게 **컨테이너와 데이터의 수명을 분리해서 생각해야 한다는 점**이 중요함.

EP.06.1에서 Writable Layer와 Bind Mount를 알아봤고, 이번에는 Named Volume으로 데이터가 유지되는 원리를 정리했음.

다음에는 `docker run` 명령어를 여러 번 입력하는 대신, 하나의 YAML 파일에서 여러 컨테이너를 정의하고 실행하는 방법을 공부할 예정임.

**Next Quest: EP.07 - Docker Compose: 여러 컨테이너를 하나로 관리하기**

---

## 참고 문서

- [Docker Docs — Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Docker Docs — docker volume create](https://docs.docker.com/reference/cli/docker/volume/create/)
- [Docker Docs — docker volume inspect](https://docs.docker.com/reference/cli/docker/volume/inspect/)
- [Docker Docs — Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
