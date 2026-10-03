# 업데이트와 복구

1. 대시보드에서 전체 일시정지합니다.
2. data/profile/secrets를 권한 제한된 별도 위치에 백업합니다. 공개 Git에 넣지 않습니다.
3. 로컬 변경을 확인하고 소스를 fast-forward 갱신합니다.

```sh
git status --short
git pull --ff-only
npm ci
uv pip install --python .venv-captcha/bin/python -r requirements-captcha.txt
npm run test:captcha
npm run test:captcha:images
sudo systemctl restart novel-collector.service
```

4. 실제 브라우저 실행·저장 회차·인증·대기 상태를 확인한 뒤 전체 시작으로 재개합니다.

재개 시 검증된 저장 목차와 정상 본문을 사용합니다. 데이터 삭제나 `reset --hard`를 일반 업데이트 절차로 사용하지 않습니다.

[전체 업데이트 문서](https://github.com/organic4597/Novel-collector/blob/main/docs/UPDATE.md)
