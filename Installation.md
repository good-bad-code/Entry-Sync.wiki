# 🚀 Installation

Entry-Sync를 설치하고 사용하는 방법을 안내합니다.

## 📋 Requirements

- Google Chrome
- Entry-Sync
- Entry 계정

## 📦 설치 방법

### 1. Repository 방문

Entry-Sync GitHub Repository에서 프로젝트를 확인합니다.

https://github.com/good-bad-code/Entry-Sync

### 2. Extension 설치

현재 Entry-Sync는 개발 중인 프로젝트이므로 Chrome 확장 프로그램을 직접 설치해야 할 수 있습니다.

Repository의 `extension/` 디렉터리에 확장 프로그램 코드가 있습니다.

### 3. Chrome 확장 프로그램 페이지 열기

Chrome 주소창에 다음을 입력합니다.

```text
chrome://extensions/
````

오른쪽 상단의 **개발자 모드**를 활성화합니다.

### 4. 확장 프로그램 불러오기

**압축해제된 확장 프로그램을 로드**를 선택합니다.

Repository에서 다운로드한 `extension/` 폴더를 선택합니다.

```text
Entry-Sync/
└── extension/
    ├── manifest.json
    ├── content.js
    ├── inject.js
    ├── popup.html
    ├── popup.js
    └── icons/
```

### 5. Entry-Sync 실행

확장 프로그램이 정상적으로 등록되었다면 Chrome의 확장 프로그램 목록에서 Entry-Sync를 확인할 수 있습니다.

Entry 사이트에서 확장 프로그램의 기능을 사용할 수 있습니다.

## 🔄 업데이트

새로운 버전이 업데이트되었다면 Repository에서 최신 코드를 받은 후 Chrome 확장 프로그램 페이지에서 **새로고침**을 실행해주세요.

## ❗ 문제 해결

설치 과정에서 문제가 발생한다면:

* [Issues](https://github.com/good-bad-code/Entry-Sync/issues)에서 기존 문제를 확인해주세요.
* 버그라면 **Bug Report**를 이용해주세요.
* 질문이나 사용법에 대한 질문은 [Discussions](https://github.com/good-bad-code/Entry-Sync/discussions)를 이용해주세요.

> ⚠️ 개발 버전에서는 설치 방법이나 기능이 변경될 수 있습니다.