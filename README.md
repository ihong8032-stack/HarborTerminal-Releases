![HarborTerminal · SSH와 SFTP를 지원하는 macOS 공개판 및 Windows 미리보기](assets/HarborTerminal-Social.jpg)

<p align="center">
  <a href="https://github.com/ihong8032-stack/HarborTerminal-Releases/releases/download/v0.2.78/HarborTerminal-0.2.78-arm64-local-public.dmg"><img src="assets/download-macos.svg" width="278" alt="macOS 다운로드 · Apple Silicon · DMG"></a>
  &nbsp;
  <a href="https://github.com/ihong8032-stack/HarborTerminal-Releases/releases/download/windows-v0.1.0.1-test.1/HarborTerminal-0.1.0.1-Public-WithGuide-TestKit.zip"><img src="assets/download-windows.svg" width="278" alt="Windows 11 테스트 버전 다운로드 · x64 · ZIP"></a>
</p>

# HarborTerminal · 하버터미널

| macOS · SSH와 SFTP 실행 화면 | Windows 11 · SSH와 SFTP 화면 시안 |
| :--- | :--- |
| [![macOS에서 SSH 파일 목록과 SFTP 탐색기를 나란히 연 모습](assets/macos-workspace.png)](assets/macos-workspace.png) | [![Windows 화면 시안에서 서버 목록, SSH 터미널, SFTP 파일 탐색기를 나란히 배치한 모습](assets/windows-workspace-preview.png)](assets/windows-workspace-preview.png) |
| **zsh와 SSH** 세션을 탭이나 분할 화면에서 사용하고 Finder와 원격 서버 사이에 파일을 전송합니다. | **PowerShell과 CMD**를 실행하고 SSH 터미널 옆에서 SFTP로 원격 파일을 탐색하고 전송합니다. |

### 4분할 화면

| macOS · SSH 세션 4개 | Windows 11 · SSH와 PowerShell 시안 |
| :--- | :--- |
| [![Web, API, Database, Worker 세션을 4분할로 표시한 macOS 실행 화면](assets/macos-split.png)](assets/macos-split.png) | [![SSH와 PowerShell을 두 개씩 연 Windows 4분할 시안](assets/windows-split-preview.png)](assets/windows-split-preview.png) |

이미지를 클릭하면 크게 볼 수 있습니다. macOS는 임시 SSH 서버와 예시 데이터를 사용한 네이티브 테스트 빌드의 실행 화면입니다. Windows는 가상 데이터로 만든 화면 시안입니다. 실제 배포 버전과 다를 수 있습니다.

<details>
<summary>macOS 로컬 터미널 보기 · zsh</summary>

[![macOS 0.2.79 테스트 빌드의 로컬 터미널](assets/macos-local-shell.png)](assets/macos-local-shell.png)

</details>

## 다운로드

GitHub 로그인 없이 아래 표에서 사용 중인 컴퓨터에 맞는 파일을 받으세요. 두 공개판 모두 SSH 서버를 최대 5개까지 저장할 수 있습니다.

| 운영체제 | 버전 | 바로 다운로드 |
| --- | --- | --- |
| macOS 14 이상 · Apple Silicon (arm64) | 0.2.78 공개판 | **[Mac용 설치 파일 받기 (DMG)](https://github.com/ihong8032-stack/HarborTerminal-Releases/releases/download/v0.2.78/HarborTerminal-0.2.78-arm64-local-public.dmg)** |
| Windows 11 22H2 이상 · x64 | 0.1.0.1 Public **테스트 1** | **[Windows용 통합 키트 받기 (ZIP)](https://github.com/ihong8032-stack/HarborTerminal-Releases/releases/download/windows-v0.1.0.1-test.1/HarborTerminal-0.1.0.1-Public-WithGuide-TestKit.zip)** |

> **Windows 테스트 버전**은 코드 서명과 실제 Windows 설치·실행 검증을 마치기 전입니다. 별도 테스트 계정에서만 사용하세요.

## macOS 설치

1. [Mac용 DMG](https://github.com/ihong8032-stack/HarborTerminal-Releases/releases/download/v0.2.78/HarborTerminal-0.2.78-arm64-local-public.dmg)를 열고 HarborTerminal을 **응용 프로그램** 폴더로 드래그합니다.
2. 응용 프로그램 폴더에서 HarborTerminal을 실행합니다.

이 빌드는 로컬 서명으로 제공되며 Apple Developer ID 서명과 공증을 받지 않았습니다. macOS가 실행을 차단할 수 있습니다.

한국어와 영어를 지원합니다. 즐겨찾기는 저장 한도에 중복으로 계산하지 않으며, 서버를 저장하지 않고 연결할 수도 있습니다.

[macOS 릴리스 및 SHA-256](https://github.com/ihong8032-stack/HarborTerminal-Releases/releases/tag/v0.2.78) · [macOS 변경 내역](CHANGELOG.md)

## Windows Public 테스트 키트 사용법

Windows 11 x64 빌드 22621 이상과 Microsoft Edge WebView2 Runtime이 필요합니다.

1. 기존 HarborTerminal 설치나 데이터가 없는 새 테스트 계정에서 [Windows용 통합 ZIP](https://github.com/ihong8032-stack/HarborTerminal-Releases/releases/download/windows-v0.1.0.1-test.1/HarborTerminal-0.1.0.1-Public-WithGuide-TestKit.zip)을 받습니다.
2. ZIP을 마우스 오른쪽 버튼으로 클릭해 **모두 추출**을 선택하고, 폴더 안의 **한글 PDF 안내서**를 먼저 엽니다.
3. 안내서에 따라 SHA-256을 확인하고 자동 검증을 실행합니다. 자동 검증이 끝나면 앱이 제거됩니다.
4. 직접 사용해 보려면 같은 폴더의 `Package.exe`로 끝나는 설치 파일을 실행하고 시작 메뉴에서 **HarborTerminal Public**을 엽니다.

보안 정책으로 실행이 차단되면 우회하지 마세요. 실제 서버나 개인 인증 정보는 사용하지 마세요.

[Windows 테스트 릴리스 및 SHA-256](https://github.com/ihong8032-stack/HarborTerminal-Releases/releases/tag/windows-v0.1.0.1-test.1)

## 다운로드 및 문의

GitHub가 자동으로 제공하는 **Source code** 압축 파일에는 배포 문서만 들어 있습니다. 설치 파일은 위 표의 DMG 또는 통합 ZIP을 선택하세요.

JH Kim · [ihong80@icloud.com](mailto:ihong80@icloud.com)

오류를 제보할 때는 운영체제와 앱 버전, 문제가 발생한 단계를 알려주세요. 비밀번호, 개인 키, 서버 주소 등은 보내지 마세요.
