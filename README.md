# HS PRO 배포

HS PRO 제품의 공식 배포 저장소입니다. 프로그램 파일은 [Releases](https://github.com/HS-PRO-DEV/HS-PRO-RELEASES/releases)에서 받을 수 있어요.

## HS STONE PRO

- 최신 버전: **v1.1.0** (라이선스 인증 적용)
- 다운로드: https://github.com/HS-PRO-DEV/HS-PRO-RELEASES/releases/download/hs-stone-pro-v1.1.0/HsStonePro-1.1.0-win-x64.zip
- 배포 페이지: https://github.com/HS-PRO-DEV/HS-PRO-RELEASES/releases/tag/hs-stone-pro-v1.1.0

### 설치·실행
1. 위 다운로드 주소에서 ZIP 파일을 받아요.
2. 새 빈 폴더(예: `문서\HS STONE PRO`)에 압축을 모두 풀어요. 압축 파일 안에서 바로 실행하지 마세요.
3. `HsStonePro.exe`를 실행해요. Windows가 "PC 보호" 창을 띄우면 **추가 정보 → 실행**을 눌러요.
4. 라이선스 창에 관리자에게 받은 코드를 입력하고 **코드 등록**을 눌러요. 코드는 PC 한 대에만 등록되고, 등록할 때 인터넷 연결이 필요해요.
5. 이후 업데이트는 프로그램의 설정 → 업데이트 칸에서 할 수 있어요. 설정과 기록은 업데이트해도 유지돼요.

업데이트 중 문제가 생기면 [수동 복구 안내](docs/UPDATE_RECOVERY.md)를 참고하세요.

## 이 저장소의 구성
- `products/<제품>/latest.json`: 프로그램이 업데이트 확인에 쓰는 서명된 최신 버전 정보예요. 직접 고치면 서명 검증에 실패해요.
- 프로그램 파일(ZIP)은 Releases에만 올려요. 태그는 `<제품>-v<버전>` 형식이에요.