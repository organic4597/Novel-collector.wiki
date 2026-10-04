# Novel Collector Wiki

로컬 파일 보관함과 예약 수집 대시보드의 설치·사용·운영 가이드입니다.

| 시작하기 | 운영하기 |
|---|---|
| [Installation — 설치](https://github.com/organic4597/Novel-collector/wiki/Installation) | [Updates — 업데이트·복구](https://github.com/organic4597/Novel-collector/wiki/Updates) |
| [Dashboard — 대시보드](https://github.com/organic4597/Novel-collector/wiki/Dashboard) | [Troubleshooting — 문제 해결](https://github.com/organic4597/Novel-collector/wiki/Troubleshooting) |
| [CAPTCHA — 자동·수동 확인](https://github.com/organic4597/Novel-collector/wiki/CAPTCHA) | [Source documentation — develop 문서](https://github.com/organic4597/Novel-collector/tree/develop/docs) |

## 핵심 기능

Windows와 Linux 모두 `node run.mjs`로 실행합니다. Linux 서비스는 같은 파일에 `--no-setup`을 사용합니다.

- 최대 두 작업, 작품 내부 회차 순차 처리
- TXT/EPUB·묶음 다운로드와 로컬 보관
- 동일 브라우저 세션의 조건부 CAPTCHA 자동 최대 **5회**
- 자동 시도 중 수동 UI 차단, 실패 후 수동 확인과 자동 재시도 버튼
- 시도별 예상 시간 갱신, 검증 목차 재사용, 상세 로그

Wiki에는 공개 설치 정보만 기록합니다. 실행 DB, 작품 본문, 비밀번호, 쿠키, 토큰, 브라우저 프로필과 운영 주소는 포함하지 않습니다.

[저장소 메인으로 이동](https://github.com/organic4597/Novel-collector)
