# King_Jo Devlog

조명희(King_Jo)의 게임 개발 일지 블로그 — https://ddkk0714.github.io

- 글: `_posts/`, 공개 전 초안: `_drafts/`
- 프로젝트 소개: `projects/`
- SNS 초안(블로그에는 안 올라감): `promo/`
- 작성 규칙과 자동화: [DEVLOG_GUIDE.md](DEVLOG_GUIDE.md)

`main`에 push하면 GitHub Actions가 자동으로 배포한다.

로컬 미리보기:

```sh
gem install jekyll jekyll-feed jekyll-seo-tag jekyll-sitemap kramdown-parser-gfm
jekyll serve --drafts
```

배포는 GitHub Pages 기본 Jekyll 환경(github-pages)으로 빌드한다.

글꼴: [네오둥근모](https://github.com/neodgm/neodgm) (SIL OFL 1.1, `assets/fonts/OFL-neodgm.txt`)
