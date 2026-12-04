# webservice - 13주차 Docker 실습

웹서비스설계 (2) 한국어 분반 13주차 실습입니다. 작은 HTML 페이지를 Nginx 이미지에 담아 Docker로 실행하고, 이미지와 컨테이너의 차이, 포트 연결, 파일 격리, 재시작과 재생성, v1에서 v2로의 변경을 확인합니다.

## 구성 파일

| 파일 | 설명 |
|---|---|
| `Dockerfile` | `nginx:1.28-alpine` 기반 이미지에 `index.html`을 복사합니다. |
| `.dockerignore` | 빌드 컨텍스트에 `Dockerfile`과 `index.html`만 포함합니다. |
| `index.html` | 실습용 웹페이지. 제목 문구로 버전(v1/v2)을 구분합니다. |

```dockerfile
FROM nginx:1.28-alpine
COPY index.html /usr/share/nginx/html/index.html
```

## 실행 방법

사전 준비: Docker Desktop(또는 Docker Engine)을 실행합니다. Linux 컨테이너 환경을 사용합니다.
이 저장소를 내려받은 폴더에서 터미널을 열고 아래 명령을 실행합니다.

### 1. v1 이미지 빌드와 실행

```powershell
docker pull nginx:1.28-alpine
docker build -t wsd13ko:v1 .
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
```

브라우저에서 http://127.0.0.1:18381 을 열면 **Release v1 is online.** 이 표시됩니다.

### 2. v2 이미지 빌드와 실행

`index.html`이 v2 상태이므로, 같은 폴더에서 새 태그로 빌드하고 다른 포트로 실행합니다.

```powershell
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

http://127.0.0.1:18383 에서 **Release v2 is online.** 이 표시됩니다.

### 3. 정리

```powershell
docker stop wsd13ko-a wsd13ko-v2
docker rm wsd13ko-a wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2
```

## 포트 구성

| 컨테이너 | 이미지 | 브라우저 접속 포트 → 컨테이너 포트 |
|---|---|---|
| `wsd13ko-a` | `wsd13ko:v1` | 18381 → 80 |
| `wsd13ko-b` | `wsd13ko:v1` | 18382 → 80 |
| `wsd13ko-v2` | `wsd13ko:v2` | 18383 → 80 |

## v1 → v2 변경 내용

`index.html`의 제목 문구 한 줄만 바꿨습니다.

```diff
-  <h1>Release v1 is online.</h1>
+  <h1>Release v2 is online.</h1>
```

| 커밋 | 내용 |
|---|---|
| `659b4a8` | v1: 시작 코드 (Dockerfile, .dockerignore, index.html) |
| `303fe28` | v2: `index.html` 제목 문구를 v1에서 v2로 변경 |

변경 내용은 `git show 303fe28` 또는 `git diff 659b4a8 303fe28`로 확인할 수 있습니다.

### 변경이 서비스에 반영되기까지

1. 로컬 `index.html`을 수정합니다. 이 시점에는 실행 중인 컨테이너가 바뀌지 않습니다. `COPY`는 빌드 시점에 파일을 이미지로 복사할 뿐, 계속 연결하지 않기 때문입니다.
2. `docker build -t wsd13ko:v2 .`로 새 이미지를 만듭니다.
3. 새 이미지로 컨테이너를 실행합니다(`docker run`). 기존 v1 컨테이너는 자동으로 교체되지 않으므로, 이번 실습에서는 다른 포트로 두 버전을 동시에 실행해 비교했습니다.

## 참고

- Docker 이미지 파일 자체는 저장소에 포함하지 않았습니다.
- 컨테이너 파일 격리 실험(`/tmp/note.txt`)은 볼륨과 바인드 마운트를 사용하지 않은 조건에서 진행했습니다. 실습 결과와 캡처는 별도 보고서(PDF)에 정리했습니다.
