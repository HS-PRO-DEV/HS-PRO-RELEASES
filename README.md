# HS PRO 배포

HS PRO 제품의 공식 배포 저장소입니다. 프로그램은 [Releases](https://github.com/HS-PRO-DEV/HS-PRO-RELEASES/releases)에서 받을 수 있습니다.

## HS STONE PRO

- 최신 버전 **v1.1.4**
- [Windows x64 ZIP 다운로드](https://github.com/HS-PRO-DEV/HS-PRO-RELEASES/releases/download/hs-stone-pro-v1.1.4/HsStonePro-1.1.4-win-x64.zip)
- [배포 페이지와 변경 사항](https://github.com/HS-PRO-DEV/HS-PRO-RELEASES/releases/tag/hs-stone-pro-v1.1.4)
- ZIP SHA-256 `699dace81bced60d291892975df85daaee10717327374e0685f27184eed7e938`

### 설치와 업데이트

**v1.1.3 이하 사용자께서는 처음 한 번 새 폴더에 수동 설치해 주세요.** 이전 버전의 업데이트 도구는 파일 교체 중 재실행을 막지 못할 수 있습니다.

1. 이미 업데이트 중이면 완료 안내까지 다시 실행하거나 파일을 옮기지 마세요. 중단 경고가 있다면 설정 → 업데이트의 복구 안내를 먼저 확인하고 백업과 복구 기록을 보존하세요.
2. 자동화와 프로그램을 종료한 뒤 ZIP 전체를 새 빈 폴더에 풀어 주세요. 기존 설치 폴더는 덮어쓰지 마세요.
3. 같은 Windows 계정에서 새 폴더의 HsStonePro.exe만 실행하세요. 인터넷에 연결해 v1.1.4 표시, 라이선스와 기존 설정을 확인한 후 바로가기를 바꿔 주세요.

신규 설치 시 Windows x64용 [.NET Desktop Runtime 10](https://dotnet.microsoft.com/ko-kr/download/dotnet/10.0)과 [Visual C++ v14 x64](https://aka.ms/vc14/vc_redist.x64.exe)가 필요합니다. LDPlayer 9.1.23.2와 9.5.48.0의 검증된 64비트 모듈을 지원합니다. 960×540 설정, 세로 게임 화면과 로컬 ADB 연결을 확인하세요.

처음 설치하신 분은 라이선스 창에서 발급받은 코드를 등록하세요.

문제가 생기면 [수동 복구 안내](docs/UPDATE_RECOVERY.md)를 참고하세요.

## 저장소 구성

프로그램은 Releases에 게시하며 각 제품의 서명된 업데이트 정보는 `products/<제품>/latest.json`에 보관합니다.
