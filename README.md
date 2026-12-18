# HS PRO 배포

HS PRO 제품의 공식 배포 저장소입니다. 프로그램은 [Releases](https://github.com/HS-PRO-DEV/HS-PRO-RELEASES/releases)에서 받을 수 있습니다.

## HS STONE PRO

- 최신 버전 **v1.1.2**
- [Windows x64 ZIP 다운로드](https://github.com/HS-PRO-DEV/HS-PRO-RELEASES/releases/download/hs-stone-pro-v1.1.2/HsStonePro-1.1.2-win-x64.zip)
- [배포 페이지와 변경 사항](https://github.com/HS-PRO-DEV/HS-PRO-RELEASES/releases/tag/hs-stone-pro-v1.1.2)
- ZIP SHA-256 `a95fa5d31df262bf4a882661cc184cb8ea1cb07a3cc806f6a544b5e610fe1dd0`

### 설치와 업데이트

1. Windows x64와 .NET 10 Desktop Runtime을 준비하세요. LDPlayer 9.1.23의 검증된 모듈, 960×540 설정 및 세로 게임 화면이 필요합니다.
2. 기존 사용자는 자동 사냥과 낚시를 종료하고 설정에서 업데이트하세요. 기존 설정과 라이선스 등록은 같은 Windows 계정에서 유지됩니다. 버전 변경 직후에는 인터넷에 연결해 라이선스 갱신을 완료하세요.
3. 처음 설치하는 경우 ZIP을 새 빈 폴더에 모두 풀고 HsStonePro.exe를 실행하세요. 다운로드 출처와 파일 해시가 일치하는지 확인하세요.
4. 라이선스 창에서 관리자에게 받은 코드를 등록하세요. 등록은 인터넷에 연결된 PC 한 대에서 가능합니다.

문제가 생기면 [수동 복구 안내](docs/UPDATE_RECOVERY.md)를 참고하세요.

## 저장소 구성

프로그램은 Releases에 게시하며 각 제품의 서명된 업데이트 정보는 `products/<제품>/latest.json`에 보관합니다.
