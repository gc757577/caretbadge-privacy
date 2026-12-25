# CaretBadge 개인정보처리방침

시행일: 2026년 12월 25일

CaretBadge(이하 "앱")는 Windows에서 텍스트 커서 옆에 현재 한/영 입력 상태를 작은 배지로 보여 주는 프로그램입니다. 이 방침은 앱이 어떤 정보를 다루고, 무엇을 하지 않는지 설명합니다.

## 요약

- 앱은 **입력한 글자, 창 제목, 이름·이메일 같은 개인 식별 정보를 수집하거나 저장하거나 전송하지 않습니다.**
- 앱에는 **인터넷으로 데이터를 보내는 기능이 없습니다.** 광고, 사용 통계 수집(분석 도구)도 없습니다.
- 앱이 다루는 정보는 모두 **사용자의 PC 안에서만** 처리됩니다.

## 1. 앱이 PC 안에서 확인하는 정보

배지를 올바른 자리에, 올바른 상태로 보여 주기 위해 아래 정보를 실행 중에 확인합니다. 이 정보는 화면 표시에만 쓰이고, 아래 3절의 로그 외에는 저장되지 않으며, 외부로 보내지지 않습니다.

| 확인하는 정보 | 이유 |
|---|---|
| 현재 입력 언어와 한/영 변환 상태(Windows 입력기 상태) | 배지에 `가`/`A`를 표시하기 위해 |
| 텍스트 커서의 화면 위치, 입력칸의 종류(편집 가능 여부, 비밀번호 칸 여부) | 배지를 커서 옆에 띄우고, 비밀번호 칸·읽기 전용 영역에서는 배지를 숨기기 위해 |
| 입력칸 내용의 길이와 첫 글자의 종류, 커서 바로 옆 글자 | 입력칸이 비어 있는지 판단하고, 커서 위치를 알려 주지 않는 프로그램에서 글자 위치로 커서 자리를 계산하기 위해. 내용은 Windows 접근성 기능(UI Automation)으로 메모리에서 잠깐 읽은 뒤 **길이·글자 종류·위치만 쓰고 바로 버리며**, 저장하거나 보내지 않습니다. 비밀번호 칸은 비어 있는지만 확인합니다. |
| 앞에 있는 창의 프로그램 이름·창 종류 | 입력칸이 있는 창인지, 앱 자신의 창인지 판단하기 위해 |
| 마우스 기본 단추를 누른 시점과 위치, 이후 키 입력 여부 | 같은 입력칸에서 클릭과 키보드 이동을 구분하기 위해. 최근 클릭만 메모리에서 잠시 비교하며 클릭 좌표를 로그에 남기지 않습니다. |
| 특정 키가 눌렸는지 여부: 한/영, 한자, 오른쪽 Alt, 오른쪽 Ctrl, Caps Lock | 한/영 전환과 Caps Lock 상태를 바로 반영하기 위해 |

**마우스 입력에 대하여:** Windows 저수준 마우스 훅으로 기본 단추 누름과 가로·세로 휠 입력 여부를 확인합니다. 스크롤 중 커서 위치를 더 자주 확인하며 휠 방향이나 이동량은 저장하지 않습니다. 마우스 이동 경로는 기록하지 않으며 원래 프로그램의 마우스 입력을 차단하지 않습니다.

**키보드 입력에 대하여:** 앱은 Windows의 저수준 키보드 훅을 사용하지만, 위 다섯 키를 구분하고, 키 입력 여부로 클릭·스크롤 판정을 취소하고 커서 위치를 잠시 더 자주 확인합니다. Windows Terminal에서는 한글 상태에서 키가 눌린 시각과 커서가 움직였는지를 메모리에서 잠시 비교해, 조합 중인 글자 옆으로 배지 위치를 맞춥니다. 다른 키의 내용(입력한 글자)은 읽어서 저장하거나 보내지 않으며, 모든 키 입력은 그대로 원래 프로그램에 전달됩니다.

## 2. 앱이 인터넷과 연결되는 경우

앱 자체는 인터넷으로 데이터를 보내지 않습니다. 다만 아래 경우에는 사용자가 누른 동작에 따라 다른 서비스가 열립니다.

1. **배지 효과 구매와 라이선스 확인(Microsoft Store 판):** 결제와 구매 확인은 Microsoft Store가 처리합니다. 앱은 Windows가 제공하는 기능으로 "배지 효과 팩을 가지고 있는지"만 확인하며, 결제 정보를 받지 않습니다. 이 과정에는 [Microsoft 개인정보처리방침](https://privacy.microsoft.com/)이 적용됩니다.
2. **의견 보내기:** 설정 창의 "의견 보내기"를 누르면 기본 브라우저에서 Google 설문지(Google Forms)가 열립니다. 설문지 주소에는 **앱 버전, Windows 빌드 번호, 설치 형태(스토어판/단독 실행 파일)** 만 미리 채워지며, 사용자 이름이나 PC 이름 같은 정보는 들어가지 않습니다. 이 설문지는 이메일 주소를 수집하지 않도록 설정되어 있고, 사용자가 직접 적어 제출한 내용만 개발자에게 전달됩니다. 설문지 이용에는 [Google 개인정보처리방침](https://policies.google.com/privacy)이 적용됩니다.
3. **스토어에 평가 남기기:** 버튼을 누르면 Microsoft Store 앱의 평가 화면이 열립니다. 앱은 아무 정보도 보내지 않습니다.

## 3. PC에 저장되는 정보

아래 파일은 사용자의 PC에만 저장되며, 앱이 외부로 보내지 않습니다.

| 파일 | 내용 | 위치(단독 실행 파일 기준) |
|---|---|---|
| 설정 파일 `settings.json` | 배지 모양·색·효과 등 설정값 | `%APPDATA%\CaretBadge\` |
| 기본 로그 `caretbadge.log` | 앱 시작·종료, 설정 변경, 오류 같은 동작 기록. 파일당 최대 1MB, 최근 5개만 남기고 자동으로 지움 | `%LOCALAPPDATA%\CaretBadge\logs\` |
| 진단 기록 `trace-*.csv` | 사용자가 실행 인수 `--trace`를 직접 붙여 실행했을 때만 생성. 프로그램 이름, 창 종류, 커서 위치, 한/영·Caps Lock 키가 눌린 시각 등 | `%LOCALAPPDATA%\CaretBadge\logs\` |

- 로그와 진단 기록에는 **입력한 글자와 창 제목이 기록되지 않습니다.**
- 로그에는 앱 실행 파일과 설정 파일의 경로가 남을 수 있고, 이 경로에는 Windows 사용자 계정 폴더 이름이 포함될 수 있습니다.
- Microsoft Store 판에서는 Windows가 같은 파일을 앱 전용 폴더(`%LOCALAPPDATA%\Packages\Rackli404.CaretBadge_c40qz2tpnmrzr\LocalCache\`)에 저장합니다.
- 단, 이 PC에서 단독 실행 파일을 먼저 써서 위 표의 폴더가 이미 있으면 Microsoft Store 판도 그 폴더를 그대로 사용합니다. 이 경우 Store 판을 제거해도 그 폴더는 남으며 직접 지울 수 있습니다.

## 4. 제3자 제공

앱은 어떤 정보도 제3자에게 제공하거나 판매하지 않습니다.

## 5. 정보 삭제 방법

- Microsoft Store 판을 제거하면 Windows가 앱 전용 폴더에 저장된 설정과 로그를 함께 지웁니다. 단, 3절에 설명한 기존 폴더에 저장된 파일은 남으므로 직접 지울 수 있습니다.
- 단독 실행 파일 판은 위 3절의 `CaretBadge` 폴더를 직접 지우면 됩니다.
- 의견 보내기로 제출한 내용의 삭제를 원하시면 아래 연락처로 알려 주세요.

## 6. 방침 변경

이 방침이 바뀌면 이 페이지의 내용과 시행일을 고칩니다. 수집하는 정보가 늘어나는 변경은 앱 업데이트 설명에도 함께 알립니다.

## 7. 연락처

앱과 이 방침에 대한 문의는 [의견 보내기 설문지](https://docs.google.com/forms/d/e/1FAIpQLSfiV-cUS2V1qbjBLYFLqLvAKauqOTU5kltQAujyNuQDCvdOBg/viewform)로 보내 주세요.

---

# CaretBadge Privacy Policy (English)

Effective date: December 25, 2026

CaretBadge ("the app") shows the current Korean/English input mode as a small badge next to the text cursor on Windows. This policy explains what information the app handles and what it does not do. If the Korean and English versions differ, the Korean version prevails.

## Summary

- The app **does not collect, store, or transmit the text you type, window titles, or personally identifiable information** such as names or email addresses.
- The app **has no feature that sends data over the internet.** It contains no advertising and no analytics.
- All information the app handles is processed **only on your PC**.

## 1. Information the app checks on your PC

To show the badge in the right place and state, the app checks the following while running. This information is used only for display, is not stored except in the logs described in section 3, and is never sent anywhere.

| Information | Purpose |
|---|---|
| Current input language and Korean/English conversion mode (Windows IME state) | To show `가` or `A` on the badge |
| On-screen position of the text cursor and the type of input field (editable, password field) | To place the badge next to the cursor and hide it in password fields and read-only areas |
| Length of the input field's content, the kind of its first character, and the characters right next to the cursor | To tell whether the field is empty, and to estimate the cursor position from character positions in programs that do not report it. The content is read briefly in memory through Windows accessibility APIs (UI Automation); **only its length, character kind and position are used and the text is discarded immediately**, never stored or sent. For password fields, the app only checks whether the field is empty. |
| Program name and window class of the foreground window | To decide whether the window has an input field and whether it is the app's own window |
| Time and position of the primary mouse button press and whether a key was pressed afterward | To distinguish clicks from keyboard navigation within the same field. The app briefly compares the latest click in memory and does not log click coordinates. |
| Whether specific keys are pressed: Hangul/English, Hanja, Right Alt, Right Ctrl, Caps Lock | To reflect mode switches and Caps Lock immediately |

**About mouse input:** A Windows low-level mouse hook detects primary button presses and horizontal or vertical wheel events. The app checks the caret position more often during scrolling. It does not store wheel direction or distance, record mouse paths, or block mouse input.

**About keyboard input:** A Windows low-level keyboard hook distinguishes the five keys above. The app also detects when a key is pressed to end click or scroll tracking and briefly check the caret position more often. In Windows Terminal, while in Korean mode, it briefly compares in memory the time a key was pressed with whether the caret has moved, to place the badge next to the character being composed. It does not store or send typed characters. Every keystroke passes through to the original program unchanged.

## 2. When the app connects to online services

The app itself does not send data over the internet. Other services open only when you take one of these actions:

1. **Purchasing and verifying Badge Effects (Microsoft Store version):** Payment and purchase verification are handled by the Microsoft Store. The app uses Windows APIs only to check whether you own the Badge Effects pack and never receives payment information. The [Microsoft Privacy Statement](https://privacy.microsoft.com/) applies.
2. **Send feedback:** Clicking "의견 보내기" (Send feedback) in the settings window opens a Google Form in your default browser. The form link is pre-filled **only with the app version, the Windows build number, and the installation type (Store or standalone executable)**; it contains no user name or PC name. The form is configured not to collect email addresses, and only what you write and submit reaches the developer. [Google's Privacy Policy](https://policies.google.com/privacy) applies to the form.
3. **Rate in the Store:** Clicking the button opens the review page in the Microsoft Store app. The app sends no information.

## 3. Information stored on your PC

The following files are stored only on your PC and are never sent by the app.

| File | Contents | Location (standalone executable) |
|---|---|---|
| Settings file `settings.json` | Badge shape, colors, effects and other settings | `%APPDATA%\CaretBadge\` |
| Log `caretbadge.log` | App start/exit, settings changes, errors. Up to 1 MB per file; only the latest 5 files are kept | `%LOCALAPPDATA%\CaretBadge\logs\` |
| Diagnostic traces `trace-*.csv` | Created only when you start the app with the `--trace` argument yourself. Program names, window classes, cursor positions, timing of Hangul/English and Caps Lock key presses | `%LOCALAPPDATA%\CaretBadge\logs\` |

- Logs and traces **never contain the text you type or window titles.**
- Logs may contain the paths of the app executable and settings file, which may include your Windows account folder name.
- In the Microsoft Store version, Windows stores the same files in the app's private folder (`%LOCALAPPDATA%\Packages\Rackli404.CaretBadge_c40qz2tpnmrzr\LocalCache\`).
- However, if the folders in the table above already exist because you used the standalone executable on this PC first, the Store version keeps using them. These folders remain after you uninstall the Store version, and you can delete them yourself.

## 4. Sharing with third parties

The app does not share or sell any information to third parties.

## 5. Deleting information

- When you uninstall the Microsoft Store version, Windows removes the settings and logs stored in the app's private folder. Files stored in the existing folders described in section 3 remain and can be deleted manually.
- For the standalone executable, delete the `CaretBadge` folders listed in section 3.
- To request deletion of feedback you submitted, contact us using the link below.

## 6. Changes to this policy

If this policy changes, we will update this page and its effective date. Changes that expand the information handled will also be announced in the app's update notes.

## 7. Contact

Please send questions about the app or this policy through the [feedback form](https://docs.google.com/forms/d/e/1FAIpQLSfiV-cUS2V1qbjBLYFLqLvAKauqOTU5kltQAujyNuQDCvdOBg/viewform).
