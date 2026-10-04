# Windows/Linux 공통 실행

## 준비

Node.js 22 이상(포함된 npm)과 Python 3.9~3.12 또는 uv를 준비합니다. Python 3.11을 권장합니다. 개발 소스는 **develop** 브랜치에 있습니다.

```sh
git clone --branch develop https://github.com/organic4597/Novel-collector.git
cd Novel-collector
node run.mjs
```

Windows PowerShell·명령 프롬프트와 Linux 터미널에서 같은 파일·명령을 사용합니다. 실행기는 부족한 npm 런타임 패키지·독립 Python/OpenCV 환경·Chromium을 준비하고 서버를 시작합니다. Node·Python/uv 자체와 Linux 운영체제의 브라우저 공유 라이브러리는 사전에 준비합니다.

```powershell
node "C:\Novel Collector\run.mjs"
```

기본 주소는 `http://127.0.0.1:8788`입니다. 로컬 `secrets/admin-login.txt`의 초기 비밀번호로 로그인하고 설정에서 변경합니다. 사이트 계정과 PIN은 대시보드에서 별도 등록합니다.

## 옵션

| 명령 | 동작 |
|---|---|
| `node run.mjs` | 필요 환경 준비 후 실행 |
| `node run.mjs --setup` | 준비만 수행 |
| `node run.mjs --check` | 설치·서버 시작 없이 점검 |
| `node run.mjs --no-setup` | 준비된 서버 실행 (서비스용) |
| `node run.mjs --test-images` | Python 이미지 테스트 |

Windows의 Python 경로는 `.venv-captcha/Scripts/python.exe`, Linux는 `.venv-captcha/bin/python`입니다. 명시한 BROWSER_PATH·PROFILE_DIR·CAPTCHA_PYTHON·HOST·PORT는 유지합니다. 현재 설치의 DB·계정·프로필을 다른 설치에서 가져오지 않습니다.

## Linux 서비스

`deploy/novel-collector.service`는 일반 설치 경로 `/opt/novel-collector`와 전용 사용자 `novelcollector`의 템플릿입니다. 서비스도 같은 실행기를 사용합니다.

```ini
[Service]
ExecStart=/usr/bin/node /opt/novel-collector/run.mjs --no-setup
```

서비스 사용자 권한과 쓰기 폴더를 준비하고 설치 전에 `--setup`, `--check`를 수행합니다. 서비스 시작은 npm·Python 설치를 반복하지 않습니다. 기존 서비스에는 ExecStart 연결 drop-in을 추가할 수 있습니다.

[전체 설치 매뉴얼 — develop](https://github.com/organic4597/Novel-collector/blob/develop/docs/INSTALL.md) · [Dashboard](https://github.com/organic4597/Novel-collector/wiki/Dashboard)
