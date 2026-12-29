<div align="center">
  <img src="docs/leaf.png" width="80" alt="Leaf PDF">
  <h1>Leaf PDF</h1>
  <p>논문과 교재를 두 쪽씩 읽고, 형광펜과 메모를 담은 PDF 사본을 저장한다.<br>
  Read two pages at a time and save your highlights and notes in a separate PDF.</p>
  <p><a href="#한국어">한국어</a> · <a href="#english">English</a></p>
  <p><strong><a href="https://github.com/imjinwon/LeafPDF-Releases/releases/latest/download/LeafPDF-Setup.exe">Windows용 다운로드 · Download for Windows</a></strong><br>
  <a href="https://github.com/imjinwon/LeafPDF-Releases/releases/latest">변경 내역 · Release notes</a>　·　<a href="PRIVACY.md">개인정보 안내 · Privacy</a></p>
</div>

![예시 교재의 두 쪽 보기와 목차, 형광펜, 페이지 메모 · A sample textbook in two-page view with the outline, a highlight and a page note](docs/reader.png)

## 한국어

### 처음 설치할 때

[설치 파일](https://github.com/imjinwon/LeafPDF-Releases/releases/latest/download/LeafPDF-Setup.exe) 하나를 실행한다. Windows x64용이며 계정이나 별도 등록 파일이 필요 없다. 설치할 때 바탕화면 바로가기를 추가할 수 있다.

**열기**를 누르거나 PDF를 창에 끌어 놓는다. 위 화면처럼 책을 펼쳐 읽으려면 **두 쪽 보기**를 누른다. 같은 버튼을 다시 누르면 읽던 쪽에서 한 쪽 보기로 돌아간다.

**기본 PDF 앱 설정**은 설치 마지막 화면이나 Leaf PDF 시작 화면에서 연다. PDF를 읽을 때는 상단 **열기**를 우클릭해도 된다. Windows 기본 앱에서 .pdf를 찾아 Leaf PDF를 선택한다. 기존 연결은 직접 변경하기 전까지 유지된다.

### 자주 쓰는 기능

- **여러 창을 하나로 모으려면** 문서 탭을 다른 창의 탭 줄로 끈다. 현재 탭 앞에 놓으면 옮긴 PDF가 열리고 뒤에 놓으면 읽던 PDF가 그대로 보인다. 탭을 옮길 두 창 모두 1.9.5 이상이어야 한다.
- **본문을 넓게 보려면** 왼쪽 **목차**나 오른쪽 **주석** 제목을 눌러 접는다. 상단의 같은 버튼을 누르면 다시 열린다. 창 폭이 좁아지면 탭과 보기·편집 도구가 한 줄에 표시된다.
- **PDF 두 개를 나란히 읽으려면** 문서 탭을 본문 왼쪽이나 오른쪽으로 끌어 놓는다. 초록색 테두리가 있는 문서에 상단 도구와 목차·주석 목록이 연결된다. 다른 쪽 본문을 클릭하면 두 문서의 위치를 유지하면서 편집 대상을 바꿀 수 있다. **나란히 보기**(Ctrl+Shift+2)를 다시 누르면 한 문서로 돌아간다.
- **쪽을 넘기려면** 본문에서 ← 또는 →를 누르거나 상단의 **이전 쪽·다음 쪽**을 누른다. 두 쪽 보기에서는 두 쪽씩, 독립 분할과 나란히 보기에서는 선택한 창만 이동한다. 검색이나 페이지 입력 중에는 커서가 이동한다. 방문 기록은 Alt+← 또는 Alt+→로 이동한다.
- **삭제와 복원**에는 Delete, Ctrl+Z(실행 취소), Ctrl+Y(다시 실행)를 쓴다. Delete는 주석 목록에서 선택한 주석을, 본문에서 현재 쪽을, 쪽 편집에서 선택한 여러 쪽을 지운다.
- **본문과 참고 문헌을 대조할 때**는 **독립 분할**을 누른다. 한쪽에 본문을 띄워 두고 다른 쪽에서 참고 문헌을 찾는다. 양쪽의 위치와 배율을 따로 조절할 수 있다.
- **문장을 표시할 때**는 글자를 드래그하고 <kbd>Ctrl</kbd> + <kbd>H</kbd>를 누른다. 본문에서 형광펜 표시를 클릭하면 지워진다. 페이지 메모는 <kbd>Ctrl</kbd> + <kbd>M</kbd>으로 남긴다.
- **읽던 문장을 찾을 때**는 <kbd>Ctrl</kbd> + <kbd>F</kbd>로 본문을 검색하거나 오른쪽 주석 목록에서 메모를 선택한다. 텍스트가 없는 스캔본에서는 검색과 텍스트 형광펜을 사용할 수 없다.
- **필요한 쪽만 모을 때**는 **쪽 편집**에서 순서를 바꾸거나 쪽을 추출한다. 여러 파일을 한 권으로 만들려면 **PDF 병합**에서 위에서 아래로 순서를 정한다.

### 주석을 저장할 때

**저장**(<kbd>Ctrl</kbd> + <kbd>S</kbd>)을 처음 누르면 주석을 포함할 PDF 사본의 위치를 묻는다. 원본은 그대로 두고, 같은 탭에서 다시 저장하면 그 사본을 갱신한다. 다른 파일로 남기려면 **다른 이름으로 저장**을 선택한다.

앱은 읽던 위치와 배율을 자동으로 기억한다. 파일명 앞에 **●**가 보이면 아직 저장하지 않은 주석 또는 쪽 변경이 있다.

### 업데이트

**0.9.15, 1.9.1, 1.9.2, 1.9.3, 1.9.4, 1.9.5 사용자는 앱을 다시 열고 ‘업데이트하고 다시 시작’을 누른다.**

**업데이트가 뜨지 않거나 서버 주소를 찾지 못할 때** 문서를 저장하고 앱을 닫은 뒤 현재 버전용 패치나 전체 설치 파일을 한 번 실행한다. 1.9.6부터 기본 DNS 조회가 실패하면 앱이 업데이트 서버 도메인만 Google Public DNS에 HTTPS로 다시 조회한다. Windows 네트워크 설정은 그대로 유지한다.

**0.9.11~0.9.14에서는 1.9.6를 한 번 직접 설치해야 한다.** 이 버전들은 업데이트 서명 확인에 필요한 모듈이 누락되어 새 버전 알림이 뜨지 않는다. 아래에서 사용 중인 버전의 패치 하나를 선택한다. 1.9.6는 구버전의 잔여 파일 중 경로와 내용이 모두 일치하는 파일만 설치 폴더 옆 별도 폴더에 백업한다.

앱을 열면 새 버전을 확인한다. 알림에서 설치 여부를 선택한다. 직접 설치하려면 문서를 저장하고 앱을 종료한 뒤 아래 파일 중 하나를 실행한다. **Ctrl+Alt+U**로 현재 버전을 확인할 수 있다.

| 현재 버전 | 1.9.6 다운로드 |
| --- | --- |
| 처음 설치하거나 버전을 모를 때 | [전체 설치 파일 · 30.7 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-Setup.exe) |
| 1.9.5 | [패치 · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-Patch.exe) |
| 1.9.4 | [패치 · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-1.9.4.exe) |
| 1.9.3 | [패치 · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-1.9.3.exe) |
| 1.9.2 | [패치 · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-1.9.2.exe) |
| 1.9.1 | [패치 · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-1.9.1.exe) |
| 0.9.15 | [패치 · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-0.9.15.exe) |
| 0.9.14 | [패치 · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-0.9.14.exe) |
| 0.9.13 | [패치 · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-0.9.13.exe) |
| 0.9.12 | [패치 · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-0.9.12.exe) |
| 0.9.11 | [패치 · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-0.9.11.exe) |
| 0.9.9 | [패치 · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-0.9.9.exe) |
| 0.9.8 | [호환 설치 · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-Setup.exe) |

패치가 맞지 않으면 전체 설치 파일을 사용한다. [1.9.6 라이브러리 소스](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-Library-Sources.zip)는 별도로 무료 제공하며 설치에 필요하지 않다.

### 오류 정보 전송

1.9.6는 사용 시간을 측정하거나 보내지 않는다. **자동으로 보내기**를 선택하면 오류가 발생했을 때 오류 종류와 앱 버전을 보낸다. 기본 선택은 **보내지 않기**이며 어느 쪽을 선택해도 모든 기능을 쓸 수 있다. **Ctrl+Alt+U**에서 언제든 변경할 수 있다.

[개인정보 안내](PRIVACY.md#한국어) · [오류 제보 및 기능 제안](https://github.com/imjinwon/LeafPDF-Releases/issues/new/choose)

## English

### Getting started

[Download the Windows x64 installer](https://github.com/imjinwon/LeafPDF-Releases/releases/latest/download/LeafPDF-Setup.exe) and run it. No account or separate registration file is required. You can add a desktop shortcut during setup.

The interface is in Korean. Click **열기** (Open) or drag a PDF into the window. Select **두 쪽 보기** (Two-page view) to read facing pages as shown above. Select it again to return to a single page without losing your place.

To open PDFs in Leaf PDF by default, choose **기본 PDF 앱 설정** on the last installer screen or the start screen, or right-click **열기** (Open) while reading. Choose Leaf PDF for .pdf in Windows Default apps. Your current choice stays in effect until you change it.

### Everyday shortcuts

- **Bring windows together.** Drag a document tab to the tab bar of another window. Drop it before the active tab to show the incoming PDF, or after it to keep the current PDF visible. Both windows need version 1.9.5 or later.
- **Make room for reading.** Click the outline or annotations heading to hide the panel. Use the toolbar to reopen it. Tabs and viewing tools share a row in narrow windows.
- **Read two PDFs side by side.** Drag a tab onto the left or right half of the reading area. Click either document to connect it to the toolbar, outline and annotations. A green border marks the active document. Press **나란히 보기** (Ctrl+Shift+2) again to return to one document.
- **Turn pages** with ← or → in the document or the previous and next buttons. Two-page mode turns one spread at a time. Split and side-by-side modes turn pages only in the active pane. Use Alt+← and Alt+→ for reading history.
- **Delete and restore.** Press Delete to remove a selected annotation in the sidebar, the current page in the document or selected pages in the page organizer. Press Ctrl+Z to undo and Ctrl+Y to redo.
- **Compare a passage with its references.** Select **독립 분할** (Split view). Keep the passage on one side while you scroll and zoom through the references on the other.
- **Mark a sentence.** Select the text and press <kbd>Ctrl</kbd> + <kbd>H</kbd>. Click the highlight on the page to remove it. Press <kbd>Ctrl</kbd> + <kbd>M</kbd> to add a page note.
- **Find a passage.** Use <kbd>Ctrl</kbd> + <kbd>F</kbd> to search, or select a note in the right sidebar to jump to it. Search and text highlighting require a PDF with selectable text.
- **Organize pages.** Use **쪽 편집** (Edit pages) to reorder or extract pages. Choose **PDF 병합** (Merge PDFs) to combine files in the order listed, from top to bottom.

### Saving your annotations

The first time you press <kbd>Ctrl</kbd> + <kbd>S</kbd> in a tab, choose where to save the annotated PDF. Leaf PDF keeps the original intact and updates the same copy when you save again in that tab. Choose **다른 이름으로 저장** (Save As) to pick a new destination.

Leaf PDF remembers your reading position and zoom level automatically. A **●** before the filename means you have unsaved changes to annotations or pages.

### Updates

**On 0.9.15, 1.9.1, 1.9.2, 1.9.3, 1.9.4 or 1.9.5, reopen Leaf PDF and choose Update and restart.**

**If the update prompt is missing or DNS lookup fails**, save your documents, close the app, and run the matching patch or the full installer once. Starting with 1.9.6, if system DNS fails, the app retries only update service hostnames via Google Public DNS over HTTPS. Windows network settings stay unchanged.

**Versions 0.9.11 through 0.9.14 require a one-time manual update to 1.9.6.** A missing signature verification module prevented the update prompt from appearing. Choose the patch for your current version below. Version 1.9.6 backs up known leftover files to a separate folder beside the installation directory when both their paths and contents match.

Leaf PDF checks for updates at startup. Choose whether to install when prompted. To update manually, press **Ctrl+Alt+U** to check your version, save your documents, close the app and run one file.

| Current version | Download 1.9.6 |
| --- | --- |
| First install or unsure | [Full installer · 30.7 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-Setup.exe) |
| 1.9.5 | [Patch · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-Patch.exe) |
| 1.9.4 | [Patch · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-1.9.4.exe) |
| 1.9.3 | [Patch · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-1.9.3.exe) |
| 1.9.2 | [Patch · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-1.9.2.exe) |
| 1.9.1 | [Patch · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-1.9.1.exe) |
| 0.9.15 | [Patch · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-0.9.15.exe) |
| 0.9.14 | [Patch · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-0.9.14.exe) |
| 0.9.13 | [Patch · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-0.9.13.exe) |
| 0.9.12 | [Patch · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-0.9.12.exe) |
| 0.9.11 | [Patch · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-0.9.11.exe) |
| 0.9.9 | [Patch · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-from-0.9.9.exe) |
| 0.9.8 | [Compatibility setup · 9.0 MiB](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-1.9.6-Setup.exe) |

Use the full installer if a patch cannot be applied. The [corresponding library sources for 1.9.6](https://github.com/imjinwon/LeafPDF-Releases/releases/download/v1.9.6/LeafPDF-Library-Sources.zip) are free to download separately. They are optional for installation.

### Optional error reports

Version 1.9.6 does not measure or send usage time. Select **자동으로 보내기** (Send automatically) to report the error category and app version when a problem occurs. The default is **보내지 않기** (Do not send). All features remain available either way. Press **Ctrl+Alt+U** to change this later.

[Privacy notice](PRIVACY.md#english) · [Report a bug or suggest a feature](https://github.com/imjinwon/LeafPDF-Releases/issues/new/choose)

---

**파일 확인 · File verification**

[최신 릴리스](https://github.com/imjinwon/LeafPDF-Releases/releases/latest)의 [SHA256SUMS.txt](https://github.com/imjinwon/LeafPDF-Releases/releases/latest/download/SHA256SUMS.txt)에서 파일별 SHA-256 값을 확인할 수 있다. 실행 파일에는 Windows 게시자 서명이 없다. GitHub의 **Source code** 압축 파일에는 안내 자료와 이미지만 들어 있다.

Use the [SHA-256 checksums](https://github.com/imjinwon/LeafPDF-Releases/releases/latest/download/SHA256SUMS.txt) to verify your download. The Windows executables are unsigned. GitHub’s **Source code** archives contain documentation and images only.
