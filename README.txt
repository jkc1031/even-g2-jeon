Even G2 Live Translate v0.1.53
- 문장 보정: 없던 주어/이름 추가 금지 규칙 및 사례 예시 추가
- 문장 보정: 문맥은 다시 최근 3문장으로 복원, 문맥은 참고용으로만 사용
- 문장 보정 안전장치: 원문보다 과하게 길어진 보정 결과는 원문으로 대체

Even G2 Live Translate v0.1.52
- 문장 보정: 과잉 보정 방지 규칙 추가 (정상 문장은 변경 금지)
- 문장 보정: 보정 지시문에 STT 오류 예시 3개 추가 (정확도 향상)
- 문장 보정 ON 시 번역 문맥을 최근 3문장에서 5문장으로 확대

Even G2 Live Translate v0.1.51
- R1 이벤트 코드 정리: 화면 진입/이탈/시스템 이벤트(FOREGROUND 등)를 R1 입력으로 오인하지 않도록 명시적 무시
- R1 롱프레스 시작/뗌: SDK 상수(LONG_PRESS_START/RELEASE)가 있으면 우선 사용, 숫자 4는 레거시 폴백에서만 허용
- R1 1탭 중복 이벤트 방지 (300ms 이내 재입력 무시) - 일시멈춤/이어하기 뒤집힘 방지

Even G2 Live Translate v0.1.50
- R1 1탭: AI 화면에서 즉시 실시간 통역 복귀 (await 제거, 동기 상태 전환)
- R1 1탭: 통역 중 일시멈춤 / 다시 1탭 이어하기 경로 점검 및 오류 표시
- 요약 모드 스크롤 하단 이벤트를 R1 1탭으로 오인하지 않도록 분리
- 진단용 R1 이벤트 토스트/콘솔 로그 추가 (원인 확인 후 제거 예정)

Even G2 Live Translate v0.1.49
- AI 예상답변 및 AI 추천표현 화면에서 R1 링 1탭 터치 시 실시간 통역 강제 복귀(forceReturnToTranslation) 엔진 탑재
- 320ms 터치 딜레이 타이머 제거로 R1 링 1회 탭 즉시 반응 보장
- 통역 화면 강제 덮어쓰기(raw/force) 및 스트림 재활성화로 통역 복귀 체감 보장

Even G2 Live Translate v0.1.48
- AI 추천표현 4개 확장(캐주얼/정중/간결/대체) 및 1:1 직독직해 매핑
- 예상답변 및 AI 추천표현 화면에서 R1 링 1탭 터치 시 실시간 통역 모드로 100% 즉시 복귀
- R1 링 0번(Click) 및 2번(Scroll Down) 터치 디코더 호환성 강화

Even G2 Live Translate v0.1.47
- R1 링 롱프레스 푸시투토크(PTT) AI 영작 엔진 탑재 (쉬운 구어체 3문장 + 직독직해 한글)
- R1 링 1회 탭 시 실시간 통역 즉시 이어하기(Resume)

개인용 G2 래퍼 (EvenHub 미게시)
- index.html : even_g2_live_translate_hud.html 사본 (원본 수정 시 다시 복사)
- app.json   : g2-microphone 권한 선언 (스키마는 SDK 문서와 대조 필요)
실행: 로컬 서버(예: npx serve) → evenhub qr 로 QR 생성 → Even Realities 앱에서 스캔
