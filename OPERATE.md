# 1회차 봉인 체크리스트

1. `examples/test-000001.csv` 형식으로 확정 CSV를 준비합니다. 각 시간은 +09:00을 남깁니다. 실제 운영은 별도 `ROUND-` 번호를 사용합니다.
2. 원본의 SHA-256을 계산합니다. 이 시점부터 줄바꿈과 문자 인코딩까지 변경하지 않습니다. 공개할 파일만 선별합니다.
3. [GitHub 릴리스 변경 방지](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases)를 활성화하고, 초안에 CSV와 체크섬을 첨부한 뒤 검토합니다. 게시 후 화면의 Immutable 표시와 다운로드한 파일의 체크섬을 확인합니다.
4. [OpenTimestamps 공식 클라이언트](https://github.com/opentimestamps/opentimestamps-client)의 `ots stamp 파일.csv`로 원본 바이트의 증명을 요청합니다. `ots info 파일.csv.ots`로 상태를 확인합니다. 파일 원본은 캘린더에 업로드하지 않습니다.
5. 충분한 시간이 지난 뒤 `ots upgrade 파일.csv.ots`를 실행합니다. 확정 증명은 공식 웹 검증기 또는 설정된 Bitcoin 노드와 `ots verify 파일.csv.ots`로 독립 확인합니다. 대기 증명을 확정으로 표시하면 안 됩니다. 기존 릴리스에 파일을 덧붙이지 말고 증명을 별도 변경 불가 릴리스로 발행합니다.
6. 원본을 수정하지 않고 정정 회차를 추가합니다. 오래된 노션 데이터는 별도의 이관본으로 표시하고 소급하여 검증됐다고 하지 않습니다.
