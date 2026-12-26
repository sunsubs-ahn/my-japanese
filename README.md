# 나의 일본어 첫걸음 (웹앱 · PWA)

히라가나·가타카나 짝꿍 46자와 말하기 표현을 익히는 일본어 첫걸음 웹앱입니다.
파스텔 톤 + 개구체(Gaegu) 글꼴, 기기 안 `localStorage`에만 학습 기록을 저장합니다(서버·개인정보 없음).

## 기능

- **진행률 카드** — 오늘까지 외운 것(짝꿍 46자 + 등록한 말하기 표현), 히라가나/가타카나/말하기 표현 진행 막대
- **글자표** — 5열 오십음도 46자. 칸마다 히라가나·가타카나 짝꿍을 같은 높이·크기로 나란히, 아래에 한글 발음
- **글자 상세 바텀시트** — 맨 위 히라가나·가타카나 2개 동시 표시, 한글 발음 + 로마자, ‘이렇게 외워 보세요’ 팁, 예시 단어 2개, 발음 듣기(Web Speech API `ja-JP`, rate 0.85), 외웠어요 토글, 이전/다음
- **말하기 표현** — 처음엔 0개(빈 상태). 직접 추가·수정·삭제, 발음 듣기, 외웠어요 토글
- **연습 카드** — 플래시카드(앞면 표시: 둘 다/히라가나만/가타카나만, 범위: 전체/안 외운 글자만, 섞기)와 4지선다 퀴즈(글자 보고 한글 발음 맞히기)

## 구성

- `index.html` — 앱 본체(HTML/CSS/JS 단일 파일)
- `manifest.webmanifest`, `sw.js` (버전 `my-japanese-v1`, 네트워크 우선/캐시 폴백)
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`

## 저장 키

- `localStorage["jp-firststep-v1"]` — `{ learned: [글자 인덱스...], speaking: [{id, jp, read, meaning, note, learned}] }`

## 배포

GitHub Pages(`main` 브랜치 루트) → https://sunsubs-ahn.github.io/my-japanese/
