# 창업서류 생성기 GitHub Pages 공개 — 진행 상태 (2026-11-30 23:1x)

## 완료
- 원본 Claude 아티팩트의 실제 페이지 소스(프레임 HTML 안에 포함된 1MB 단일 문서)를 그대로 받아와 공개용 `index.html`로 재구성: `work/generator-site/index.html`
  - 수정: 4단계 '카카오톡 채널 1:1 채팅'(https://pf.kakao.com/_xbDbxaX/chat), '더불어살기 정민제' 성함 제거(화면·Word 표지·문서 속성), '© 2026 더불어살기. All rights reserved.' 추가, OG 태그·공식 채널 안내 링크 추가
  - 금지어 점검: 대행·보장·환불·숨고·크몽·국비·국가지원·정민제·60만원 → 0건 (페이지·생성 DOCX 모두)
- 실제 동작 검증(비로그인 브라우저): 기관 이름 입력 → `20261130pm1054_테스트재가복지센터_장기요양_창업서류_검토초안.docx` 다운로드 성공, 23,661바이트, 8개 장, 표 14개, [수정] 107곳, python-docx로 열림 확인
- 새 썸네일: `work/blog-2026-11-30-startup-docs-generator/thumbs_new/` (render_thumbnails.py 신규 디자인, 1200×1200 3장)
- 재발행 원고(URL 확정 반영): `블로그_원고_v4.md`, `카페_원고_v4.md`, `chunks_blog_v4.json`(7청크), `chunks_cafe_v4.json`(6청크)
- 블로그 하단 표준 블록(상위 10편·100선 19~21 대체용): `work/deulsalgi-standard/footer_block_blog.html`
- 사이트 파일 묶음: `downloads/deulsalgi-startup-docs_사이트파일.zip`
- 임시 공개 미리보기(제3자 프록시): https://raw.githack.com/minjei322-cloud/.github/site-preview/index.html — `.github` 저장소 `site-preview` 브랜치에 푸시해 둠(실사이트가 뜨면 브랜치 삭제)

## 막힘 — GitHub 권한
Pickle의 GitHub 연결(App 토큰)이 `minjei322-cloud`에서 다음을 허용하지 않는다.
- `gh repo create`, `POST /user/repos` → 403 Resource not accessible by integration (createRepository)
- `POST /repos/{owner}/{repo}/pages` → 403 (Pages 생성·삭제 모두)
- 쓰기(푸시)는 가능 → `.github`의 `site-preview` 브랜치에 미리보기 푸시로 검증함

## 다음 단계(대표님이 저장소 생성·Pages 켜기 후)
1. `git push origin main` (work/generator-site 로컬 저장소, 커밋 2개 준비됨)
2. `https://minjei322-cloud.github.io/deulsalgi-startup-docs/` 비로그인 검증 + DOCX 다운로드 재검증
3. `work/deulsalgi-standard/footer_template.md`, `scheduled-actions/📝-장기요양-100선-매일-3편-발행/action.md`의 생성기 URL 교체
4. 블로그 224498361765 · 카페 6540 재발행(v4 청크, 새 썸네일 3장)
5. 상위 10편 + 100선 19~21번 하단 블록 교체(`footer_block_blog.html`)
