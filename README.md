# 이스 SEVEN 한글패치 (시험판)

Steam판 **Ys SEVEN** 비공식 한글패치입니다. 게임 파일은 포함하지 않으며, 설치할 때 내 PC의 게임 파일에 번역을 덧입힙니다.

**[한글패치 ZIP 다운로드](https://github.com/m4k2g1p9-coder/ys-seven-korean-patch/releases/download/v1.10/Ys-SEVEN-Korean-Patch-v1.10.zip)** · [릴리스 및 변경 내역](https://github.com/m4k2g1p9-coder/ys-seven-korean-patch/releases/tag/v1.10)

새 판(v1.10)은 게임 폴더를 확인하고 고를 수 있는 설치 창이 추가되었습니다. 번역과 패치 데이터는 v1.0과 같으며, 버전 표기를 v0.00 형식으로 바꿨습니다. v1.0을 이미 설치했다면 다시 설치하지 않아도 됩니다.

![타이틀 화면(메뉴 그림은 원문 영어)](images/seven_title.jpg)
![대사 화면](images/seven_dialog.jpg)
![메뉴 화면(메뉴 그림은 원문 영어)](images/seven_menu.jpg)

## 설치와 제거

1. 게임과 런처를 종료하고 ZIP을 새 폴더에 모두 풉니다.
2. `Ys SEVEN 한글패치 설치.bat`을 실행하면 「한글패치 설치」 창이 열리고, Steam 라이브러리에서 게임 폴더를 자동으로 찾아 「게임 설치 폴더」 칸에 채웁니다. 찾지 못했거나 다른 곳에 설치했다면 [찾아보기...]로 폴더를 고르거나, 경로를 칸에 붙여 넣거나, 게임 폴더를 창 또는 설치 .bat 위에 끌어다 놓으세요. 폴더를 확인하고 [설치]를 누르면 설치되며, 진행 기록과 결과가 같은 창에 나옵니다. 설치 창은 레지스트리를 읽거나 쓰지 않습니다.
3. 원본 파일은 게임 폴더의 `KoreanPatch_Backup`에 백업됩니다. 제거는 제거 .bat을 실행해도 같은 창이 열리니 [제거] 버튼을 누르거나, Steam의 「게임 파일 무결성 확인」을 사용하세요.
4. 런처에서 게임 언어는 일본어로 둡니다.

## 참고

- 폰트는 패치에 포함하지 않고, 설치할 때 `font.bin`을 치워 시스템 폰트를 쓰게 합니다.
- 지원 빌드는 Steam buildid 2135016입니다. 다른 빌드에서는 설치가 막힙니다.
- 실제 게임에서 전체 플레이로 확인하지 못한 시험판입니다.

## 알림

- 비공식 팬 번역이며 게임 제작사와 무관합니다. 게임은 별도로 구입해야 합니다.
- 번역 오류와 화면 깨짐은 [Issues](https://github.com/m4k2g1p9-coder/ys-seven-korean-patch/issues)로 알려 주세요.
- 글꼴 라이선스(Noto Sans/Serif KR, SIL OFL 1.1)는 ZIP의 `licenses` 폴더에 있습니다.
