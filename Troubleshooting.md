# 문제 해결

| 증상 | 확인 |
|---|---|
| 재시도 버튼의 경로 없음 | 새 화면과 서버 버전이 일치하는지 확인. 서버 재시작·화면 새로고침 |
| 목차 시간 초과 | 누적/예상 회차·더 보기 상태 확인. 시간 초과에 한해 새 탐색 1회 |
| POSITION_UNCERTAIN | 임계값·실제 이미지 후보 확인. 임의로 낮추지 않음 |
| ANALYZER_UNAVAILABLE | Python/OpenCV 설치와 서비스 사용자 실행 권한 |
| CAPTCHA_INPUT_BLOCKED | 화면의 슬라이더가 다른 요소에 가려졌는지 확인 |
| VERIFY_RESULT_UNKNOWN | 늦은 토큰을 재사용하지 않음. 새 챌린지로 제한된 시도 |
| 대시보드 지연 | 상세 로그 실시간 갱신 정지, 조회 간격, 숨긴 탭·프레임, CPU/디스크 확인 |

본문이 없는 회차는 기록하고 다음 회차를 처리합니다. 더 이상 수집할 필요가 없는 예약은 **예약 삭제**로 제거할 수 있고, 보관함 자료는 유지됩니다. 요청 대기 경고는 일반 실패 5회 누적이 아니라 서버의 HTTP429·Retry-After 요청 제한에 대한 안내입니다.

## 진단

```sh
systemctl status novel-collector.service
journalctl -u novel-collector.service
.venv-captcha/bin/python -c "import cv2, numpy; print(cv2.__version__, numpy.__version__)"
npm run test:captcha
```

실행 환경에서 얻은 계정·쿠키·토큰·proof·수집 본문·개인 운영 주소는 이슈나 Wiki에 첨부하지 않습니다. 일반 오류 코드·시도 횟수·처리 시간으로 문의할 수 있습니다.

[전체 문제 해결 문서](https://github.com/organic4597/Novel-collector/blob/main/docs/TROUBLESHOOTING.md) · [검증 현황](https://github.com/organic4597/Novel-collector/blob/main/docs/TESTING.md)
