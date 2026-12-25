# 세계로전기인력 현장 노트 (테스트)

GitHub Pages(Jekyll) 기반 정적 블로그입니다. 테마·외부 의존성 없이 GitHub Pages 기본 빌드만으로 배포됩니다.

- 배포 주소: https://pjw840706-ui.github.io/
- 저장소: https://github.com/pjw840706-ui/pjw840706-ui.github.io

## 새 글 올리기

1. `_posts/` 폴더에 `YYYY-MM-DD-영문-슬러그.md` 파일을 만듭니다.
   예: `_posts/2026-12-27-glove-check.md`
2. 파일 맨 위에 아래 형식의 front matter를 씁니다.

   ```yaml
   ---
   layout: post
   title: "글 제목"
   date: 2026-12-27 09:00:00 +0900
   description: "검색 결과에 보일 한 줄 요약"
   tags: [현장실무, 전기안전]
   ---
   ```

3. 본문을 마크다운으로 작성한 뒤 커밋·푸시합니다.

   ```bash
   git add . && git commit -m "글: 글 제목" && git push
   ```

4. 1~2분 안에 GitHub Pages가 자동으로 다시 빌드해 반영합니다.

## 구성

| 경로 | 역할 |
| --- | --- |
| `_config.yml` | 사이트 제목·주소·플러그인(jekyll-feed, jekyll-sitemap) 설정 |
| `_layouts/` | `default`(공통), `home`(글 목록), `post`(글 상세), `page`(일반 페이지) |
| `_posts/` | 블로그 글 (마크다운) |
| `assets/css/style.css` | 반응형·다크모드 대응 스타일 |
| `index.html` | 첫 화면 (글 목록) |
| `about.md` | 소개 페이지 |
| `robots.txt`, `feed.xml` | 검색엔진·구독용 (feed.xml은 jekyll-feed가 자동 생성) |
| `sitemap.xml` | jekyll-sitemap이 자동 생성 |
