# Leaf PDF · 개인정보 안내 / Privacy notice

[한국어](#한국어) · [English](#english)

## 한국어

Windows용 Leaf PDF 0.9.14 기준 · [사용 안내로 돌아가기](README.md#한국어)

### 문서와 읽기 기록

- **PDF 열기와 편집**은 이 PC에서 처리한다. PDF를 읽거나 검색하고, 주석을 남기거나 문서를 병합할 때 계정이 필요 없다.
- **읽기 기록**은 Windows 사용자별 앱 데이터의 `study-v1` 폴더에 저장한다. 앱은 PDF 내용에서 계산한 SHA-256 값으로 문서를 구분하고, 읽던 쪽과 위치, 배율, 분할 화면 상태를 기억한다. 이전 버전에서 이 PC에 저장했던 주석이 남아 있을 수 있다.
- **새 형광펜과 메모**는 읽기 화면에서 저장할 때까지 메모리에 둔다. 저장한 PDF 사본에는 주석이 포함된다. **JSON 내보내기**로 만든 파일에도 선택한 문장, 메모, 문서 식별값과 읽기 위치가 들어갈 수 있다. 공유 전 내용을 확인한다.

### 설치와 업데이트

GitHub에서 설치 파일을 받는다. 인터넷에 연결한 상태에서 처음 실행하면 앱이 Google Apps Script로 운영하는 업데이트 서버에 자동 등록한다. Google 계정은 필요 없다. 앱은 실행할 때 새 버전을 확인하고 사용자가 설치를 선택하면 패치를 내려받아 서명과 파일을 검증한다. 인터넷 없이도 PDF를 읽을 수 있다.

앱은 업데이트를 위해 임의로 만든 설치 인증값, 앱 버전, 배포 경로 식별값과 등록에 필요한 확인값을 사용한다. 서버는 등록 확인용으로 설치 인증값의 해시를 보관한다. 업데이트 확인은 오류 정보 전송 설정과 관계없이 작동한다.

### 오류 정보 전송 선택

기본 선택은 **보내지 않기**다. **자동으로 보내기**를 선택하면 PDF 열기, 주석 사본 저장, 읽기 기록 불러오기 또는 저장 중 문제가 생겼을 때 앱 버전과 오류 종류를 공통 배포 확인값과 함께 보낸다. 같은 종류는 앱을 한 번 실행하는 동안 최대 한 번 보고한다. 서버는 버전과 종류별 건수만 집계한다.

오류 보고에는 설치별 식별값이나 오류 메시지 원문을 넣지 않는다. 업데이트와 오류 보고 모두 PDF 내용, 파일명, 경로, 검색어, 주석, 읽기 위치와 Windows 계정 이름을 보내지 않는다. **Ctrl+Alt+U**에서 언제든 선택을 바꿀 수 있다. 전송을 꺼도 모든 기능을 사용할 수 있다.

### 이전 버전의 사용 시간

0.9.14은 사용 시간을 측정하거나 전송하지 않는다. 이전 동의는 오류 보고에 적용하지 않는다. 0.9.12에서 시간 공유를 켰다면 업데이트하거나 **Ctrl+Alt+U**에서 공유를 끌 때까지 앱이 측정과 전송을 시도할 수 있다. 서버는 새 시간 기록을 저장하지 않는다. 이미 저장된 비공개 기록은 이번 변경으로 삭제하지 않았다.

### 문의 전에 확인할 사항

[GitHub Issues](https://github.com/imjinwon/LeafPDF-Releases/issues)는 공개 게시판이다. 원본 PDF, 주석 JSON, 비공개 논문, 실명, 이메일 주소와 파일 경로는 올리지 않는다. 화면을 첨부할 때는 문서 탭, 목차, 본문과 주석 목록에도 민감한 내용이 보이지 않는지 확인한다.

## English

Leaf PDF 0.9.14 for Windows · [Back to the guide](README.md#english)

### Documents and reading history

- **Reading and editing** take place on your PC. You can open, search, annotate and merge PDFs without an account.
- **Reading history** is stored in the `study-v1` folder under your Windows profile’s local application data. Leaf PDF identifies a document by the SHA-256 hash of its contents and remembers your page, scroll position, zoom and split view. The folder may also contain annotations saved locally by earlier versions.
- **New highlights and notes** stay in memory until you save them in the reader. An annotated PDF copy includes your markings. Exported JSON files can contain selected passages, notes, the document identifier and your reading position. Review these files before sharing them.

### Installation and updates

GitHub hosts the installer. The first online launch registers the app with the Leaf PDF update service on Google Apps Script. No Google account is required. The app checks for updates at startup. If you choose to install one, it downloads the patch and verifies the signed manifest and file. Reading works offline.

Updates use a random installation credential, the app version, a distribution channel identifier and a registration proof. The service stores a hash of the credential to recognize registered installations. Update checks work independently of error reporting.

### Optional error reports

The default is **보내지 않기** (Do not send). If you select **자동으로 보내기** (Send automatically), the app sends the version and error category with a shared distribution proof when opening a PDF, saving an annotated copy or loading or saving reading history fails. Each category is reported at most once per launch. The service counts reports by version and category.

Reports exclude installation identifiers and raw error messages. Neither updates nor reports include PDF contents, file names, paths, search queries, annotations, reading positions or Windows account names. Change your choice at any time with **Ctrl+Alt+U**. All features work with reporting disabled.

### Usage time in earlier versions

Version 0.9.14 does not measure or send usage time. Previous consent does not enable error reports. If you enabled time sharing in 0.9.12, that version may continue measuring time and attempting uploads until you update or switch sharing off with **Ctrl+Alt+U**. The service discards those uploads. Previously saved private records were retained.

### Before posting an issue

[GitHub Issues](https://github.com/imjinwon/LeafPDF-Releases/issues) is public. Leave out original PDFs, annotation exports, unpublished research, names, email addresses and file paths. Before sharing a screenshot, check the document tabs, outline, pages and annotation sidebar for sensitive content.
