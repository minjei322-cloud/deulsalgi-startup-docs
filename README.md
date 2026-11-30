# 더불어살기 · 장기요양 창업서류 생성기

기관 이름과 지역만 넣으면 장기요양기관 창업서류 검토 초안을 Word(.docx)로 만들어 내려받는 무료 웹 도구입니다.

- 공개 주소: https://minjei322-cloud.github.io/deulsalgi-startup-docs/
- 만든 곳: 더불어살기 (노인장기요양기관 창업서류 작성교육)
- 문의: minjei322@gmail.com / 010-7407-5383 / 카카오톡 채널 1:1 채팅 https://pf.kakao.com/_xbDbxaX/chat

## 구성

- `index.html` — 페이지 전체(화면·서식 생성·Word 저장)가 한 파일에 들어 있습니다. 서버나 데이터베이스가 없고, 입력값은 방문자 브라우저 밖으로 전송되지 않습니다. 파일 생성은 docx(OOXML) 생성 라이브러리와 JSZip을 페이지 안에 함께 넣어 브라우저에서 처리합니다.
- `_src/app_raw.html` — 처음 참고한 원본 화면(보관용). 실제 배포에는 쓰지 않습니다.

## 고칠 때

`index.html`의 화면 문구와 생성 문서 내용은 파일 안에서 바로 고칠 수 있습니다. 문서 본문은 `function makeDraft`부터 이어지고, 화면 문구는 `<main>` 안에 있습니다.

## 저작권

© 2026 더불어살기. All rights reserved. 본 페이지와 서식의 무단 전재·복제 및 상업적 재배포를 금합니다.
