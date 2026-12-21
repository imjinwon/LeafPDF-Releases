# Leaf PDF · 개인정보 안내 / Privacy notice

[한국어](#한국어) · [English](#english)

## 한국어

Windows용 Leaf PDF 0.9.9 기준 · [사용 안내로 돌아가기](README.md#한국어)

### 문서와 읽기 기록

- **PDF 열기와 편집**은 이 PC에서 처리한다. PDF를 읽거나 검색하고, 주석을 남기거나 문서를 병합할 때 계정이 필요 없다.
- **읽기 기록**은 Windows 사용자별 앱 데이터의 `study-v1` 폴더에 저장한다. 앱은 PDF 내용에서 계산한 SHA-256 값으로 문서를 구분하고, 읽던 쪽과 위치, 배율, 분할 화면 상태를 기억한다. 이전 버전에서 이 PC에 저장했던 주석이 남아 있을 수 있다.
- **새 형광펜과 메모**는 읽기 화면에서 저장할 때까지 메모리에 둔다. 저장한 PDF 사본에는 주석이 포함된다. **JSON 내보내기**로 만든 파일에도 선택한 문장, 메모, 문서 식별값과 읽기 위치가 들어갈 수 있다. 공유 전 내용을 확인한다.

### 네트워크를 사용하는 기능

| 기능 | 연결 대상과 전송 정보 | 사용자가 선택할 수 있는 항목 |
| --- | --- | --- |
| 새 버전 확인 | 앱을 실행할 때 기본적으로 GitHub에 `latest.json`을 요청한다. 요청 헤더에는 앱 이름과 버전이 포함된다. | <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>U</kbd>에서 현재 버전과 배포 주소를 확인한다. 주소를 바꾸면 지정한 서버로 요청을 보낸다. |
| 업데이트 다운로드 | 앱은 이 PC에서 설치 파일을 대조한다. 사용자가 다운로드를 선택하면 배포 서버에서 해당 패치 또는 전체 설치 파일을 받는다. | 다운로드 전에 파일 종류와 용량을 확인할 수 있다. 패치 수신이나 검증에 실패하면 전체 파일을 받을지 다시 선택한다. |

업데이트 요청에는 PDF 본문, 파일명, 검색어, 읽기 기록이나 주석을 첨부하지 않는다. 인터넷 연결이 없어도 이 PC에 저장한 PDF를 열 수 있다.

### 문의 전에 확인할 사항

[GitHub Issues](https://github.com/imjinwon/LeafPDF-Releases/issues)는 공개 게시판이다. 원본 PDF, 주석 JSON, 비공개 논문, 실명, 이메일 주소와 파일 경로는 올리지 않는다. 화면을 첨부할 때는 문서 탭, 목차, 본문과 주석 목록에도 민감한 내용이 보이지 않는지 확인한다.

## English

Leaf PDF 0.9.9 for Windows · [Back to the guide](README.md#english)

### Documents and reading history

- **Reading and editing** take place on your PC. You can open, search, annotate and merge PDFs without an account.
- **Reading history** is stored in the `study-v1` folder under your Windows profile’s local application data. Leaf PDF identifies a document by the SHA-256 hash of its contents and remembers your page, scroll position, zoom and split view. The folder may also contain annotations saved locally by earlier versions.
- **New highlights and notes** stay in memory until you save them in the reader. An annotated PDF copy includes your markings. Exported JSON files can contain selected passages, notes, the document identifier and your reading position. Review these files before sharing them.

### Network activity

| Feature | Connection and data | Your options |
| --- | --- | --- |
| Update checks | At launch, Leaf PDF requests `latest.json` from GitHub by default. The request header includes the app name and version. | Press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>U</kbd> to see the version and update source. If you change the source, requests go to the server you select. |
| Update downloads | Leaf PDF checks your installation locally. When you choose to download, it requests the appropriate patch or full installer from the update server. | Review the file type and size first. If the patch download or verification fails, you decide whether to download the full installer. |

Update requests do not include PDF content, filenames, search terms, reading history or annotations. You can open local PDFs offline.

### Before posting an issue

[GitHub Issues](https://github.com/imjinwon/LeafPDF-Releases/issues) is public. Leave out original PDFs, annotation exports, unpublished research, names, email addresses and file paths. Before sharing a screenshot, check the document tabs, outline, pages and annotation sidebar for sensitive content.
