# 웹서비스설계 13주차 Docker 실습

Nginx 기반의 정적 웹페이지를 Docker 이미지로 빌드하고 컨테이너로 실행하는 실습입니다.

## 파일 구성
| 파일 | 설명 |
|---|---|
| `Dockerfile` | `nginx:1.28-alpine` 기반, `index.html`을 Nginx 웹 경로에 복사 |
| `.dockerignore` | 빌드에 `Dockerfile`, `index.html`만 포함 |
| `index.html` | 실습 페이지 (현재 v2) |
| `evidence/` | 실습 01~07 캡처 |

## 실행 방법
Docker Desktop(또는 Docker Engine)을 실행한 뒤, 이 폴더에서:

```bash
# 이미지 빌드
docker build -t wsd13ko:v2 .

# 컨테이너 실행 (호스트 18383 → 컨테이너 80)
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

브라우저에서 http://127.0.0.1:18383 접속 → `Release v2 is online.`

정리:
```bash
docker stop wsd13ko-v2 && docker rm wsd13ko-v2
docker image rm wsd13ko:v2
```

## 실습에서 사용한 포트
| 컨테이너 | 이미지 | 호스트 포트 → 컨테이너 포트 |
|---|---|---|
| wsd13ko-a | wsd13ko:v1 | 18381 → 80 |
| wsd13ko-b | wsd13ko:v1 | 18382 → 80 |
| wsd13ko-v2 | wsd13ko:v2 | 18383 → 80 |

## 변경 기록 (v1 → v2)
- **v1**: `<h1>Release v1 is online.</h1>` (커밋 `v1 init`)
- **v2**: `index.html`의 제목을 `<h1>Release v2 is online.</h1>`으로 변경 (실습 06 커밋)
- 로컬 파일만 수정해서는 실행 중인 v1 컨테이너가 바뀌지 않으며,
  `docker build`로 새 이미지를 만들고 그 이미지로 새 컨테이너를 실행해야 v2가 반영됨을 확인했습니다.