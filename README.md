# 알테어 Windows 런처

[Windows 64비트 설치 파일 다운로드](https://github.com/03gomm/artea-updates/releases/download/desktop-v1.0.3/ArteaDesktop-win-Setup.exe) · [1.0.3 변경 내역과 SHA-256](https://github.com/03gomm/artea-updates/releases/tag/desktop-v1.0.3)

**별도로 받은 알테어 2026-12-18 본편 ZIP이 필요합니다.** GitHub에서는 런처와 업데이트만 제공합니다.

1. 게임을 종료하고 설치 프로그램을 실행하세요. Windows용 .NET Desktop Runtime 10(x64)이 필요합니다. 현재 설치 파일은 Windows 게시자 인증서가 없습니다. 보안 프로그램이 차단하면 설치를 중단하고 표시된 알림을 개발자에게 알려 주세요.
2. 시작 메뉴의 **알테어**를 열고 **기존 게임 연결**에서 원본 ZIP 또는 압축을 푼 폴더의 `Game.exe`를 선택하세요. 원본 파일이 수정됐다면 최초 배포 ZIP을 선택하세요.
3. 연결이 끝나면 **게임 시작 → 이어하기**를 선택하세요. 이후에도 시작 메뉴의 알테어로 실행해야 새 로직이 적용됩니다. 예전 폴더의 실행 파일은 그대로 남습니다.

1.0.1 이상을 쓰고 있다면 기존 런처를 다시 여세요. 실행할 때마다 런처와 게임 로직, 맵·타일셋·스프라이트·BGM·효과음의 변경분을 자동으로 확인합니다. 서명과 파일 해시 검증을 마치고 교체하며, 에셋 적용이 실패하면 이전 파일을 복원합니다. 인터넷에 연결할 수 없으면 기존 설치본으로 플레이할 수 있습니다. 업데이트에 반복해서 실패하면 새 설치본을 확인하세요.

같은 PC와 Windows 계정의 `%APPDATA%\Artea - Marmo\Game.rxdata`를 사용합니다. 로직을 바꾸기 전에 기존 리포트를 `%LOCALAPPDATA%\ArteaLibrary\backups`에 복사합니다. 다른 PC로 세이브를 옮기려면 게임을 종료하고 직접 백업해야 합니다. 플레이 기록을 GitHub에 보내지 않습니다.

## 1.0.3에서 별명 바꾸기

게임 메뉴에서 **포켓몬 → 원하는 포켓몬 → 별명 짓기**를 선택하고 10자 이내로 입력하세요.

| 키 | 동작 |
| --- | --- |
| Enter | 결정 |
| Esc | 취소하고 기존 이름 유지 |
| Backspace | 한 글자 삭제 |
| Del | 모두 삭제 |

별명을 지우려면 **Del → Enter → 확인** 순서로 누르세요. 주인공 이름 입력 중에도 Backspace와 Del을 사용할 수 있습니다.

[런처 오픈소스](https://github.com/03gomm/artea-launcher) · [Code signing policy](https://github.com/03gomm/artea-launcher/blob/main/CODE_SIGNING.md)

---

<details>
<summary>기존 HTML 리소스 도구 사용법 · 원본 폴더에만 적용</summary>

[런처 한 파일 다운로드](https://github.com/03gomm/artea-updates/releases/latest/download/ArteaLauncher.html) · [릴리스와 변경 내역](https://github.com/03gomm/artea-updates/releases)

Windows용 알테어 테스트 빌드를 이미 가지고 있는 분을 위한 리소스 업데이트 도구입니다. 이 저장소에는 게임 본편이나 개인 리포트가 들어 있지 않습니다.

## 시작하기

1. 기존 ZIP을 풀어 둔 `Artea` 폴더에 `ArteaLauncher.html`을 넣습니다. 게임이 실행 중이면 종료하세요.
2. Chrome 또는 Edge에서 HTML을 열고 **게임 폴더 선택**을 누릅니다.
3. `Game.exe`가 있는 `Artea` 폴더를 선택해 파일 변경을 허용합니다. 다른 폴더나 드라이브 전체를 선택하지 마세요.
4. 업데이트가 끝나면 탐색기에서 `Game.exe`를 직접 실행합니다.

이후 런처를 열면 저장한 폴더의 권한이 유지되는 경우 자동으로 확인합니다. 권한이 만료됐다면 다시 확인하거나 폴더를 선택하세요. 인터넷이 없어도 기존 게임을 실행할 수 있습니다.

## 변경과 복원

- 서명된 목록을 확인한 뒤, 등록된 이미지·소리·안내 문서 중 해시가 다른 파일만 받습니다. 실행 파일, 게임 로직, 리포트는 갱신하지 않습니다.
- 게임 폴더의 `ArteaBackup`에 패치 대상의 이전 파일을 보관합니다. **이전 버전 복원**은 직전 패치를 되돌리며 **다시 확인**은 이를 다시 적용합니다.
- **파일 검사**로 패치 대상의 손상 여부를 확인하고 필요한 파일을 다시 받을 수 있습니다.
- 리포트는 별도로 백업하세요. Windows에서 `Win + R`을 누른 후 `%APPDATA%\Artea - Marmo`를 입력하면 `Game.rxdata`를 찾을 수 있습니다.

## 2026.12.18.1

첫 패치는 기존 ZIP의 `실행 안내.txt` 한 개만 갱신합니다. 리소스 런처는 폴더에서 읽은 파일이나 플레이 기록을 서버에 보내지 않습니다.

</details>

made by 김든든


