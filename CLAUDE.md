# AI 증명사진 스튜디오

## 프로젝트 구조

단일 파일 웹앱 (`index.html`). 빌드 도구 없음.

## 기술 스택

- HTML/CSS/JS (단일 파일)
- Tailwind CSS (CDN)
- JSZip (CDN) - ZIP 다운로드
- Google Gemini API (`gemini-2.5-flash-image`, v1beta)

## 핵심 로직

- 사용자가 API 키 직접 입력 (서버리스)
- 원본 사진 + 프롬프트를 `generateContent` API로 전송
- `responseModalities: ['IMAGE']`로 이미지 생성, `imageConfig.aspectRatio: '3:4'`로 증명사진 비율 지정
- API 키는 주소(`?key=`)가 아니라 `x-goog-api-key` 헤더로 전송
- 요청은 동시에 최대 3건씩 대기열로 처리, 요청당 90초 타임아웃
- 일시적 429(요청 제한)만 exponential backoff 재시도 (최대 3회, 1·2·4초). 한도 소진(일일 한도 등)·400/401/403은 재시도 안 함
- 키 오류(400 키 무효·401·403)나 한도 소진(429 quota)이 확인되면 아직 보내지 않은 요청은 보내지 않고 카드에 '요청하지 않음'으로 표시. 결과 화면에서 새 키를 넣어 실패·미실행 카드만 다시 요청할 수 있음(키는 저장하지 않음)

## 스타일 (6종)

표준/부드러운/신뢰감 x 정면/측면

## 배포

- Vercel: https://ai-id-photo-studio.vercel.app/
- main 브랜치에서 직접 배포

## 주의사항

- 모델명 변경 시 `generateImageAPI` 함수의 apiUrl 수정 필요 (line ~524)
- 프롬프트는 `PHOTO_STYLES` 배열에 정의 (line ~253)
- 강압적 프롬프트는 AI 생성 실패를 유발할 수 있으므로 균형 유지
