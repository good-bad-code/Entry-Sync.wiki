# 📖 Usage

Entry-Sync의 기본적인 사용 방법을 안내합니다.

---

## 🚀 시작하기

Entry-Sync를 설치한 후 Entry 사이트에 접속하면 확장 프로그램의 기능을 사용할 수 있습니다.

설치 방법은 [Installation](Installation)을 참고해주세요.

---

## 🔄 데이터 동기화

Entry-Sync는 여러 환경에서 Entry 관련 데이터를 동기화할 수 있도록 설계되었습니다.

기본적인 흐름은 다음과 같습니다.

```text
Entry
  ↓
Entry-Sync
  ↓
동기화 서버
  ↓
다른 Entry-Sync 클라이언트
  ↓
Entry
````

변경 사항이 발생하면 Entry-Sync가 동기화 과정에 참여하고,
연결된 클라이언트에 변경 사항을 전달할 수 있습니다.

---

## 🧩 Extension 사용

Chrome에서 Entry-Sync가 설치되어 있는지 확인합니다.

```text
chrome://extensions/
```

Entry-Sync가 활성화되어 있다면 Entry 사이트에서 확장 프로그램의 기능을 사용할 수 있습니다.

---

## 🔌 연결 상태

Entry-Sync는 실시간 통신을 위해 WebSocket 기반의 연결을 사용할 수 있습니다.

연결에 문제가 있는 경우 다음을 확인해주세요.

* 인터넷 연결 상태
* Entry-Sync Extension이 활성화되어 있는지 확인
* Chrome Extension 오류 확인
* Chrome Developer Tools의 Console 확인
* Extension을 새로고침한 후 다시 시도

---

## 🐛 문제가 발생했다면

### 버그인 경우

GitHub의 **Issues → Bug Report**를 이용해주세요.

가능하면 다음 정보를 함께 제공해주세요.

* 발생한 문제
* 재현 방법
* 예상했던 동작
* 실제 동작
* 브라우저
* 브라우저 버전
* Entry-Sync 버전
* 관련 오류 로그

### 질문이나 아이디어인 경우

GitHub **Discussions**를 이용해주세요.

* 사용 방법 질문
* 개발 관련 질문
* 기능 아이디어
* 프로젝트에 대한 의견

---

## 🔐 보안 문제

보안 취약점은 공개 Issue나 Discussion에 작성하지 마세요.

자세한 제보 방법은 [Security Policy](https://github.com/good-bad-code/Entry-Sync/security/policy)를 확인해주세요.

---

## 🔗 관련 문서

* [Installation](Installation)
* [Development](Development)
* [Project Structure](Project-Structure)
* [Architecture](Architecture)