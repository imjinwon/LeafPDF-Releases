# Leaf PDF · 개인정보 안내 / Privacy notice

[한국어](#한국어) · [English](#english)

## 한국어

Windows용 Leaf PDF 0.9.12 기준 · [사용 안내로 돌아가기](README.md#한국어)

### 문서와 읽기 기록

- **PDF 열기와 편집**은 이 PC에서 처리한다. PDF를 읽거나 검색하고, 주석을 남기거나 문서를 병합할 때 계정이 필요 없다.
- **읽기 기록**은 Windows 사용자별 앱 데이터의 `study-v1` 폴더에 저장한다. 앱은 PDF 내용에서 계산한 SHA-256 값으로 문서를 구분하고, 읽던 쪽과 위치, 배율, 분할 화면 상태를 기억한다. 이전 버전에서 이 PC에 저장했던 주석이 남아 있을 수 있다.
- **새 형광펜과 메모**는 읽기 화면에서 저장할 때까지 메모리에 둔다. 저장한 PDF 사본에는 주석이 포함된다. **JSON 내보내기**로 만든 파일에도 선택한 문장, 메모, 문서 식별값과 읽기 위치가 들어갈 수 있다. 공유 전 내용을 확인한다.

### 설치와 업데이트

- 설치 파일과 이전 버전용 패치는 GitHub에서 내려받는다. 0.9.12는 처음 인터넷에 연결해 실행할 때 Google Apps Script로 운영하는 Leaf PDF 업데이트 서버에 자동 등록한다. Google 계정은 필요 없다.
- 앱은 임의로 생성한 설치 식별값과 앱 버전, 배포 경로를 식별하는 값과 등록에 필요한 확인값을 사용한다. 서버는 설치 식별값의 해시, 마지막 확인 버전과 날짜를 저장해 등록 수와 최근 7일·30일 업데이트 확인 수를 집계한다. 이 정보는 사용 시간 공유를 꺼도 업데이트 확인에 사용한다.
- 새 버전이 있으면 사용자가 설치 여부를 결정한다. 앱은 업데이트 서버에서 받은 패치의 발행자 서명과 파일 내용을 검증한다. 인터넷에 연결하지 못하면 다음 실행에서 다시 확인한다.
- 업데이트와 통계 전송에 PDF 본문, 파일명, 파일 경로, 검색어, 주석, 읽기 위치 또는 Windows 계정 이름을 포함하지 않는다.

### 선택 사항인 사용 시간 공유

기본 선택은 **공유 안 함**이다. 거절해도 모든 기능을 사용할 수 있다. **Ctrl+Alt+U**에서 언제든지 변경할 수 있다.

공유에 동의하면 앱은 Leaf PDF 창이 활성 상태인 시간을 한국 시간 기준 날짜별로 합산해 초 단위로 보낸다. 창을 최소화하거나 다른 앱을 사용하는 시간은 제외한다. 창을 켜 둔 채 자리를 비운 시간은 포함될 수 있다. 오프라인 기록은 다음 연결 시 전송할 수 있다.

운영자는 비공개 Google Drive 보고서에서 최근 30일의 일별 합계와 설치 환경별 사용 시간을 확인한다. 같은 Windows 사용자 환경에는 고정 번호가 붙는다. 한 사람이 여러 기기를 쓰면 여러 설치로 집계될 수 있다. 공유를 끄면 앱은 새 시간 전송을 중단하고 기기에 저장한 시간 기록을 지운다. 이미 보낸 기록은 즉시 사라지지 않으며, 보고서가 갱신될 때 최근 30일 범위를 벗어난 기록을 정리한다.

### 문의 전에 확인할 사항

[GitHub Issues](https://github.com/imjinwon/LeafPDF-Releases/issues)는 공개 게시판이다. 원본 PDF, 주석 JSON, 비공개 논문, 실명, 이메일 주소와 파일 경로는 올리지 않는다. 화면을 첨부할 때는 문서 탭, 목차, 본문과 주석 목록에도 민감한 내용이 보이지 않는지 확인한다.

## English

Leaf PDF 0.9.12 for Windows · [Back to the guide](README.md#english)

### Documents and reading history

- **Reading and editing** take place on your PC. You can open, search, annotate and merge PDFs without an account.
- **Reading history** is stored in the `study-v1` folder under your Windows profile’s local application data. Leaf PDF identifies a document by the SHA-256 hash of its contents and remembers your page, scroll position, zoom and split view. The folder may also contain annotations saved locally by earlier versions.
- **New highlights and notes** stay in memory until you save them in the reader. An annotated PDF copy includes your markings. Exported JSON files can contain selected passages, notes, the document identifier and your reading position. Review these files before sharing them.

### Installation and updates

- GitHub hosts the installer and patches for older versions. On its first online launch, 0.9.12 registers with the Leaf PDF update service hosted on Google Apps Script. No Google account is required.
- The app uses a random installation identifier, the app version, a distribution channel identifier and a registration proof. The service stores a hash of the installation identifier, the last reported version and the date of the last update check. The publisher can count registrations and installations that checked for updates in the last 7 and 30 days. Update checks continue when time sharing is disabled.
- You choose whether to install an available update. The app verifies the publisher’s signature on the patch manifest and checks the downloaded file. If the connection fails, the app retries on the next launch.
- Update and usage requests exclude PDF contents, filenames, paths, search terms, annotations, reading position and Windows account names.

### Optional usage time sharing

**공유 안 함** (Do not share) is the default choice. All features remain available if you decline. Press **Ctrl+Alt+U** to change your choice.

If you opt in, the app reports daily foreground time in seconds by calendar day in Korean time. Minimized windows and time spent in other apps are excluded. Time away from the keyboard can count while the window is active. Offline totals may be sent when connectivity returns.

A private Google Drive report shows the publisher daily totals and usage by installation for the last 30 days. Each Windows user environment has a stable number. A person using multiple devices may appear more than once. Turning sharing off stops new time reports and clears local time records. Previously reported totals remain until the report refreshes and the dates fall outside the 30-day window.

### Before posting an issue

[GitHub Issues](https://github.com/imjinwon/LeafPDF-Releases/issues) is public. Leave out original PDFs, annotation exports, unpublished research, names, email addresses and file paths. Before sharing a screenshot, check the document tabs, outline, pages and annotation sidebar for sensitive content.
