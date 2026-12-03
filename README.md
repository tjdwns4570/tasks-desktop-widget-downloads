# 할 일 위젯 (Tasks Widget)

**Windows와 Mac** 바탕화면에서 **Google Tasks(할 일 목록)** 를 바로 보고 관리하는 위젯입니다.

A small desktop widget for Windows and macOS to view and manage your Google Tasks.

## 다운로드 / Download

| | 설치 파일 |
|---|---|
| 🪟 **Windows** (10/11) | [TasksWidget-3.0.0-x64-setup.exe](https://github.com/tjdwns4570/tasks-desktop-widget-downloads/releases/download/app-3.0.0/TasksWidget-3.0.0-x64-setup.exe) |
| 🍎 **Mac** (macOS 11 이상, Intel·Apple 칩 모두) | [TasksWidget-3.0.0-universal.dmg](https://github.com/tjdwns4570/tasks-desktop-widget-downloads/releases/download/app-3.0.0/TasksWidget-3.0.0-universal.dmg) |

한 번 설치하면 새 버전은 위젯이 알려 주고 **자동으로 업데이트**돼요. 다시 받을 필요가 없어요.
Once installed, the widget updates itself.

이전 Windows 위젯(2.x)을 쓰고 있다면 아무것도 안 해도 돼요. 자동으로 새 위젯으로 바뀌고 설정·D-day·별표·Google 연결이 그대로 이어져요.

## 설치 방법 / How to install

### Windows
1. 위 Windows 설치 파일을 받아 실행하면 끝이에요.
2. "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 누르세요. (개인이 만든 앱이라 뜨는 안내예요.)

### Mac
1. 위 `.dmg` 파일을 받아 더블클릭하고, **할 일 위젯** 아이콘을 **응용 프로그램(Applications)** 폴더로 끌어다 놓으세요.
2. 응용 프로그램에서 **할 일 위젯**을 실행하세요.
3. "열 수 없음 / Apple이 확인할 수 없음" 창이 뜨면 **완료**를 누르세요. (**휴지통으로 이동**은 누르지 마세요.)
4. **시스템 설정 → 개인정보 보호 및 보안**에서 맨 아래로 내려가 **그래도 열기**를 누르고, 암호나 Touch ID를 입력한 뒤 **열기**를 누르세요. 처음 한 번만 하면 돼요.
   - 혹시 "손상되었기 때문에 열 수 없습니다"가 뜨면 터미널에 아래 한 줄을 붙여 넣고 다시 실행하세요.
     ```
     xattr -cr "/Applications/할 일 위젯.app"
     ```
5. 위젯은 화면 맨 위 **메뉴 막대 아이콘**에서 보이기/숨기기, 빠른 추가(⌥⌘T)를 쓸 수 있어요.

### Google 연결 (Windows·Mac 공통)
1. 위젯의 **Google 연결**을 누르고 안내를 읽은 뒤 **브라우저에서 계속**을 누르세요.
2. 내 Google 계정을 고르세요.
3. **"Google에서 확인하지 않은 앱"** 화면이 나오면 왼쪽 아래 **고급**을 누르고, 맨 아래 **…(으)로 이동(안전하지 않음)** 을 누르세요. 개인이 만든 앱이라 Google 심사를 받지 않아서 나오는 안내예요.
4. **Google Tasks 보기 및 수정**을 허용하면 끝이에요.

## 주요 기능 / Features

- 바탕화면에서 Google Tasks 목록과 할 일을 바로 확인, 추가, 완료, 수정
- 오늘/전체/별표 보기, 달력 보기, D-day 칸, 하위 할 일, 찾기
- 빠른 추가 단축키 (Windows `Ctrl+Alt+T`, Mac `⌥⌘T`)
- 인터넷이 끊겨도 체크와 수정이 유지되고, 연결되면 자동으로 Google에 보내요
- 테마 색, 배경 투명도, 로그인 시 자동 실행
- 별도 서버 없이 내 컴퓨터에서 Google API와 직접 통신

## 개인정보 / Privacy

위젯은 Google Tasks 권한만 사용하며, 할 일 데이터를 개발자나 제3자에게 전송하지 않습니다.
자세한 내용은 [개인정보처리방침 (Privacy Policy)](PRIVACY.md)을 확인하세요.

## 문의 / Contact

tjdwns4570@gmail.com
