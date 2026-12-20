Even G2 Stanford Word Coach v1.1.55
- Each uploaded file is added as its own custom list, named after the file (e.g. 옥스포트3000_(1~100), 옥스포트3000_(101~200))
- Uploading another file keeps the existing lists
- Re-uploading a file with the same list name replaces that list (no duplicates)
- Numbers written in the file are kept (#101 stays #101)
- Word headers are detected as "N. word [pos]" (real files) or "#N word [pos]"; example sentences are not split
- ⭐ 복습함 / ✅ 패스함 are selectable lists in the dropdown with item counts
- In 복습함: R1 2-tap = remove from review. In 패스함: R1 Long Press = remove from pass (move back to learning)
- R1 1-tap: Next | R1 2-tap: Review (⭐) | R1 Long Press: Pass (✅)  [chips: 1탭 다음 · 2탭 복습 · 길게 패스]
- Multi-API key pool support

[Change history]
- v1.1.55: 복사한 단어를 직접 붙여넣는 입력칸을 파일 첨부 아래에 안내 문구와 함께 명확히 표시, 입력칸 확대.
- v1.1.54: 문장생성 버튼을 초급/중급/고급 수준 선택 줄 오른쪽으로 이동 (하단 독립 버튼 제거).
- v1.1.53: 예문 목록 저장 버튼 제거, 수준 선택(초급/중급/고급)을 그 자리로 이동. '문장생성' 버튼 한 번 클릭으로 목록 인식 -> 문장 생성 -> 커스텀 리스트 자동 저장. 생성 버튼이 숨겨져 문장이 안 만들어지던 문제 수정.
- v1.1.52: 커스텀 업로드 UI 간소화. 파일 고르기 버튼을 업로드 영역 맨 위로 이동. '✨ 단어·숙어로 문장 만들기'를 누르면 목록 인식 후 바로 문장 생성(중간 '문장 생성 시작' 단계 제거). 문장 만들기 모드에서 하단 '단어 목록 확인하기' 버튼 숨김 (예문 목록 저장 모드의 저장 버튼은 유지).
- v1.1.51: 문장 생성 끊어읽기 개선. 영어·한글 청크를 의미 덩어리(2~4단어, 명사구·전치사구·동사구) 기준으로 나누도록 프롬프트 변경. 검증 추가: 청크당 평균 2단어 미만이면 '청크 과다 분할' 사유를 붙여 재요청.
- v1.1.50: 문장 생성 실패 원인 수정. 탈락 문장만 사유(단어 수, 슬래시 불일치)를 붙여 최대 2회 재요청. 단어 수 자가 점검 문구 추가. 실패 알림에 수준과 목표 단어 수, 실제 사유 표시, API 안내는 API 오류일 때만 표시. 안내 문구와 리스트 이름 예시에서 옥스포드 관련 표현 제거.
- v1.1.50: '단어·숙어로 문장 만들기' 버튼 무반응 버그 수정. 951행의 너무 이른 renderUploadMode() 호출이 선언 전 변수(TDZ) 오류를 일으켜 이벤트 등록이 멈추던 문제를 해결. 호출을 이벤트 등록 뒤로 이동.
v1.1.48
- 단어·숙어 목록 문장 생성 모드 추가: 초급(10~13단어) / 중급(14~17단어) / 고급(18~22단어) 선택
- 단어 10개씩 묶어 Gemini 호출, 빠진 단어는 재요청, 여러 API 키 순환 사용
- 생성 결과 검증: 문장 2개, 길이 범위, 슬래시 개수(영/한 일치), 단어 포함 여부, 금지 기호
- 검증 실패 항목은 1개씩 재확인 후 여전히 실패하면 제외하고 실패 목록 표시
- 표준 형식(■ 번호 단어 [품사] : 뜻 / [발음], 1./2. 문장, 해설 단어/숙어/문법)으로 조립
- 커스텀 리스트 저장 + txt 파일 자동 다운로드 (리스트 이름: 원본이름 · 문장(수준))
v1.1.47
- 마크다운 기호 자동 제거: 백틱(`)과 별표(**, *)가 화면과 안경에 그대로 보이던 문제 해결
- 웹 HUD 카드 표시와 안경 전송이 같은 정리 단계(cleanMarkdown)를 거침
- 저장된 목록 원본은 바꾸지 않고 표시할 때만 정리 (기존 목록 그대로 사용 가능)

v1.1.46
- 해설 라벨(단어:/숙어:/문법:) 제거, 해설 내용만 표시
- 구분선 "---"를 "___"로 변경: 문장 2개 -> ___ -> 해설: -> 해설 내용(단어/숙어/문법 순서는 유지, 라벨만 없음)

v1.1.45
- 카드 표시 순서 정리: 헤더 -> 1·2번 문장(영어/한글) -> --- -> 해설: -> 단어/숙어/문법
- 해설 블록이 문장마다 나뉘어 있어도 같은 종류끼리 모아 한 번만 표시 (해설 : 띄어쓰기 형식도 인식)
- 저장된 원본 텍스트는 바꾸지 않고, 화면·안경 표시할 때만 정리 (기존 목록 그대로 사용 가능)
- 안경 전송 길이는 카드당 최대 720자로 확인 (1000자 제한 이내)

v1.1.44
- 업로드 파서를 공통 함수(splitWordBlocks)로 통합. 줄바꿈이 빠져 한 줄로 합쳐진 텍스트도 "■ 번호 단어 [품사]"마다 카드 1개로 분리 (1/1, ■51+■52 한 카드 문제 수정)
- 이미 저장된 목록은 앱 로드 시 자동 재분할 (재업로드 불필요)
- 업로드 시 파일의 헤더 개수와 나뉜 카드 수가 다르면 경고 알림 표시

v1.1.43
- 진행 표시를 패스 후 남은 개수가 아닌 목록 전체 기준으로 변경 (예: #51 (1/50))
- 업로드 카드 나누기 보강: 번호 + 영어 단어 + [품사] 또는 : 뜻 형태의 헤더 줄이 나올 때마다 새 카드로 나눔 (한 카드에 단어가 섞이는 문제 대응)

v1.1.42
- 안경 전송 타임아웃을 2.5초에서 8초로 늘림 (타임아웃은 실패로 바로 단정하지 않고 다음 방식 시도)
- 전송 순서: 업그레이드(textContainerUpgrade) -> 재구성(rebuildPageContainer) -> 페이지갱신(updatePageContainer)
- 상태 줄에 성공한 방식, 응답 시간, 응답값 표시 (진단용)
- 안경 전송 전 제어문자/이모지/폭 없는 문자 제거, 1000자 초과 시 잘라서 전송

v1.1.41
- 스마트폰 화면에 "👓 안경 상태" 줄 추가: 연결됨 / 연결 시도 중 / 연결 실패 / 전송 완료 시각 / 전송 실패 사유 표시
- 안경 연결 전에 들어온 화면 내용은 버리지 않고 보관했다가, 연결되면 바로 안경에 전송
- 페이지 로드 후 안경 연결을 최대 10회(3초 간격) 재시도
- 단어장 업로드 직후 안경 화면을 강제로 새 내용으로 교체 (기존 "Word Coach 준비 완료" 고정 문제 대응)
- 안경이 전송을 거부(응답 false)한 경우도 실패로 기록

v1.1.40
- 업로드 파일 형식 추가: '■ 번호 단어 [품사] : 뜻 / [발음]' 제목 줄을 단어 시작 줄로 인식 (예: ■ 51 advertising [명] ...)
- 제목 줄 뒤에 붙은 예문(■ 79 airline ... [에어라인] 1. The ...)은 다음 줄로 분리
- 화면 표시는 ■ 기호를 그대로 유지, 단어 이름 비교(현재 단어 추출)에서만 ■ 제외
- 학습 리스트 버튼에 선택된 리스트 이름과 개수를 항상 표시
- 단어 이름 추출에서 '#301. board'의 '.'이 섞이던 문제 수정
- 옥스포트3000_(051~100) 파일: 50개 단어 인식 확인

v1.1.39
- 학습 리스트 선택을 네이티브 콤보박스 대신 📚 버튼 + 직접 만든 목록으로 교체(Even App 안에서 펼쳐지지 않던 문제 대응). 항목 선택 시 기존 리스트 전환 로직 그대로 실행.
- 목록 펼침 중에는 내용 갱신을 미루고, 바깥을 누르면 닫힘.
- 파일 업로드: "📂 파일 고르기" 버튼으로 바꾸고, 선택한 파일명과 크기를 표시. 직접 붙여넣기 칸은 그대로 유지.

v1.1.38
- 학습 리스트 드롭다운이 펼쳐진 상태에서 내용이 비워지던 문제 수정. 목록이 펼쳐져 있으면 갱신을 미루고, 내용이 같으면 다시 만들지 않음.
- 선택한 커스텀 리스트를 삭제하는 🗑 삭제 버튼 추가(커스텀 리스트 선택 시에만 표시, 확인창 후 삭제).
- 삭제 시 해당 리스트의 진행 위치만 지움. 복습(⭐)·패스(✅) 단어와 진행 위치는 그대로 유지.
- 남은 커스텀 리스트 중 첫 번째를 자동 선택, 없으면 복습 목록으로 이동.

v1.1.37
- 단어 예문 100개(1~100번, 200문장)를 구문 단위로 다시 끊고, 영어와 한글 직독직해 덩어리 개수를 1:1로 맞춤.
- 데이터(words_data.json)의 advanced/supreme 영어 문장에 슬래시(/) 구문 끊기 반영, 한글 해석과 같은 개수로 매칭.
- 화면 코드 변경 없음(버전 번호만 갱신). 구문 끊기 데이터는 words_data.json에 반영.

v1.1.36
- 반전 모드에서도 괄호 안 영어 문장에 구문 슬래시(/) 끊어 읽기를 적용.

v1.1.35
- 예문 순서 반전 기능 추가: 상단 🔁 버튼으로 '영어 먼저'와 '한글 직독직해 먼저'를 전환합니다.
- 반전 모드: 한글 직독직해 줄이 먼저, 영어 원문이 괄호 안에 뒤따릅니다. (데이터의 한글 해석은 이미 슬래시로 끊겨 있어 그대로 사용)
- 선택한 순서는 저장되어 앱을 다시 열어도 유지됩니다. 웹 카드와 안경 화면에 같이 적용됩니다.

v1.1.34
- 안경 화면: IPA 발음기호 대신 한글 발음 표시 (예: [엑티비티]). 이븐 G2 글꼴이 IPA를 그리지 못하기 때문입니다.
- 100단어 한글 발음 표 추가 (KO_PRON). 표에 없는 단어는 기존 방식(v1.1.33)으로 표시합니다.
- 웹 카드의 사전 발음기호는 그대로 유지합니다.

v1.1.33
- Glasses display: IPA pronunciation symbols that the G2 font cannot draw were disappearing (e.g. [əˈkwaɪər] showed as [kwa r]).
- Inside [ ] only, IPA is converted to easy English spelling before sending to the glasses (e.g. [uh-kwaier], [uh-kraws]). Web card is unchanged.
- Stress marks become hyphens between syllables; ordinary English words are never changed.
v1.1.32
- Listening (long press) status line now shows a live volume meter: "🎙 듣는 중 (손을 떼면 전송) ||||...." (8 cells).
- Level = RMS of each mic PCM chunk x4 (same method as the English coach app), decays 0.85 per 150ms.
- Glasses status line refreshes every 400ms while listening only; meter stops on release.
v1.1.31
- Long press (listening/thinking): the card title line is replaced by the status line ("🎙 듣는 중 (손을 떼면 전송)" / "🤔 답변 만드는 중..."). The card body is shown in full below it.
- Returning to the original card (long press on an answer page) shows the title line again.
v1.1.30
- Long press (listening/thinking): the status line is shown at the top, followed by the full original card. The 5-line limit was removed.
- Cleanup: removed the VOICE_CARD_LINES constant and the separator line.
v1.1.29
- Answer pages: 1탭 next page (last page wraps to first), 2탭 previous page (first page wraps to last).
- Long press on an answer page returns to the original card (no new question from the answer page). Ask a new question from the card.
- Answer page size changed from 6 to 10 lines (plus one header line). Header: 1탭 다음 · 2탭 이전 · 길게 원문.
v1.1.27
- R1 ring: 1탭 next card, 2탭 previous card (first card wraps to last). ⭐ review and ✅ pass are phone (web button) only.
- R1 long press: glasses mic opens while held, release sends the question to Gemini (audio WAV). Answer uses the current card if related, otherwise general English knowledge.
- Voice states on glasses: listening / thinking / answered. Long answers split into pages (6 lines each); 1탭 next page, 2탭 previous page or back to card.
- Web: 🎙 길게 질문 button = press once to start listening, press again to send.
- Note: R1 event codes follow the study app; confirm on the real device.
v1.1.26
- Glasses text wrapped at 65 columns per line (navi app method: ASCII 1, non-ASCII 2, word-aware break). Web card unchanged.
v1.1.25
- Restored top title line and R1 hint line (web HUD and glasses title)
- Hid "- 어원/팁" line on card (display only)
v1.1.24
- Removed top title line (list/number/progress) and R1 hint line on web HUD and glasses
- Card: "#N word [pos]" + "- 뜻 / 발음:" merged into one line "#N word [pos] : meaning / [pron]" (display only; stored data unchanged)
v1.1.23
- Review/pass: 1-second toast at bottom of phone screen (no confirm), glasses notice kept on next card
v1.1.22
- R1 2탭 (review) and long press (pass): phone alert popups removed; a short notice is shown at top of the next glasses card and moves on immediately
v1.1.21
- Glasses: normal card text sent in full, no page split (same as English coach original text). Page split removed.
- R1 mapping restored: 1탭 next word, 2탭 review add, long press pass
v1.1.20
- Glasses: full card text split into pages (max 200 chars), [n/m] shown
- R1 1탭: next page of same card, then next word. 2탭: previous page, then review add (first page)
v1.1.19
- Glasses text: removed 6-line / 260-char limit; full card (title + all lines) is sent
v1.1.18
- Added Even G2 glasses SDK connection (same method as g2-english-coach): waitForEvenAppBridge, startup page, textContainerUpgrade (150ms throttle, 2.5s timeout)
- Glasses screen now updates on every card change (title + card text, max 260 chars, 6 lines)
- R1 ring events connected: 1탭 next, 2탭 review add, long press pass (same functions as the web buttons)
- Mobile: 커스텀 리스트 저장하기 button is full width and 44px tall; textarea resize only vertical
- Browser-only use shows no glasses (expected). Real glasses output needs checking in the Even App.
v1.1.17
- 버튼 배치 정리: 다음(전체 폭) 아래 2열에 복습/패스/초기화/음성. 라벨을 짧게 (다음, ⭐ 복습, ✅ 패스, 🗑 초기화, 🔊 음성 ON/OFF, ↩️ 복습 해제, ↩️ 패스 해제).
- 상단 R1 칩 문구 간결화 (1탭 다음 · 2탭 복습 · 길게 패스).
- 복습함/패스함 전체 초기화 버튼은 각 목록에서 동일하게 표시 (기능 변경 없음).
- R1 매핑, 음성출력 동작, 청크 규칙은 변경 없음.
v1.1.16
- 영어 예문과 한글 해석 줄 모두 슬래시 청크 표시 (슬래시가 없는 한글 해석은 조사 뒤에서 자동 분할, 기존 슬래시는 유지).
- 헤더, 뜻/발음 줄은 변경 없음. 음성 읽기는 영어 예문만 그대로.

- v1.1.15: 음성출력 ON/OFF (MacroDroid TTS). Button "🔊 음성출력 OFF/ON" in the action row, OFF at app start. When ON, each card that appears (next, review, pass, dropdown change) reads its first 2 English example sentences via the same MacroDroid trigger as the English coach app (even_tts). Headers, Korean lines and slashes are not read. Turning OFF stops the queue. R1 mapping unchanged (1-tap Next, 2-tap Review, Long Press Pass). Not yet tested on real Even G2 glasses or real MacroDroid.
- v1.1.14: 복습함/패스함 전체 초기화. Each 목록 screen shows a "전체 초기화" button only in 복습함 or 패스함. It asks for confirmation, then empties that list and removes its resume position. The other list and custom lists are unchanged. Passed words are already hidden from custom lists (checked).
- v1.1.13: 복습함/패스함 resume. The last word you were on in 복습함 or 패스함 is saved (by word text, slashes ignored) when you move on, and reopening starts from that word. If it was removed, the same position is used (or the first word if out of range). Custom lists are unchanged.
- v1.1.12: English example chunk reading. Example sentences get slash (/) chunks for 직독직해 (Korean lines and headers unchanged). Saved review/pass keys ignore slashes and spaces, so existing data still matches. Display only; file contents unchanged.
- v1.1.5: Dynamic custom list registration using uploaded filename; removed hardcoded presets
- v1.1.6: Multi-file lists kept side by side; same-name replace; file numbers kept; word-header split fixed for "N. word [pos]" format (verified: 옥스포트3000_(1~100) = 100 items, (101~200) = 100 items with #101~#200)
- v1.1.7: Added ⭐ 복습함 and ✅ 패스함 as selectable lists (item counts shown); dropdown uses tree format (|__ name (n개)); items can be moved back to learning from 복습함/패스함 (복습 해제 / 패스 해제)
- v1.1.8: Dropdown layout changed: custom lists stay under "📁 내 커스텀 업로드 리스트" only; 복습함 and 패스함 appear below a separator as separate entries
- v1.1.9: Restored icons in dropdown: ⭐ 복습함 and ✅ 패스함
- v1.1.10: Item counts shown on 복습함(n) and 패스함(n); dropdown refreshes with counts on every change
- v1.1.11: Resume per list. The last word shown in a custom list is saved (g2_list_progress); reselecting the list or reopening starts from the word after it. If all words are done, starts from #1.
\nv1.1.28
- R1 long press: while listening/thinking, the current word card stays on the glasses (first 5 lines) with a status line added below. Previously the card was replaced by the title only.
