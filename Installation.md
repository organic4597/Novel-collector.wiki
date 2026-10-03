# 설치

## 준비

Node.js 22+, Python 3.9+, Git, Chromium과 운영체제 브라우저 라이브러리를 준비합니다.

```sh
git clone https://github.com/organic4597/Novel-collector.git
cd Novel-collector
npm ci
npx playwright install chromium
uv venv --python python3 .venv-captcha
uv pip install --python .venv-captcha/bin/python -r requirements-captcha.txt
npm start
```

기본 주소는 `http://127.0.0.1:8788`입니다. 로컬 `secrets/admin-login.txt`에서 초기 비밀번호를 확인하여 로그인하고 설정에서 변경합니다. 사이트 자동 로그인 계정과 PIN은 대시보드에서 별도로 등록합니다.

## 서비스

`deploy/novel-collector.service`는 `/opt/novel-collector`와 전용 사용자 `novelcollector`를 기준으로 한 템플릿입니다. 경로·브라우저 cache·쓰기 권한을 맞춘 뒤 systemd에 등록합니다.

| 환경값 | 용도 |
|---|---|
| HOST / PORT | 기본 loopback / 8788 |
| BROWSER_PATH | 실제 Chromium 실행 파일 |
| PROFILE_DIR | 현재 설치의 브라우저 프로필 |
| CAPTCHA_PYTHON | 기본 `.venv-captcha/bin/python` |
| CAPTCHA_MIN_SCORE / CAPTCHA_MIN_MARGIN | 평가한 분석 임계값 |

이미지 임계값 미설정은 제출 보류입니다. 시험 프로필 `0.85`/`0.12`를 운영 정확도 보장값으로 해석하지 마세요. 실제 표본을 평가한 뒤 적용합니다. 자동 시도 한도는 5회입니다.

Linux 브라우저 의존성은 배포판별로 준비합니다. Rocky/RHEL에서 Debian 전용 의존성 설치 명령을 그대로 적용하지 않습니다.

[전체 설치 매뉴얼](https://github.com/organic4597/Novel-collector/blob/main/docs/INSTALL.md) · [Dashboard](https://github.com/organic4597/Novel-collector/wiki/Dashboard)
