# HCR Blog

An English-language personal blog for sharing notes and lessons from studying, research, and projects. It uses Jekyll with the Chirpy theme and is deployed through GitHub Pages.

## 콘텐츠 작업 흐름

1. 메모와 원자료를 `_inbox/`에 작성합니다.
2. 공개 가능한 내용만 골라 `_drafts/`에서 글로 발전시킵니다.
3. 사실관계, 출처, 개인정보와 문장을 직접 검토합니다.
4. 검토가 끝난 글을 `_posts/`로 옮겨 공개합니다.

`_inbox/`와 `_drafts/`는 로컬 전용이며 Git에 추적되지 않습니다. 공개 가능한 최종 게시물과 재사용할 작업 규칙·템플릿만 저장소에 공유합니다.

AI를 이용한 작성·편집 작업은 [`AGENTS.md`](AGENTS.md)를 따르며, 카테고리와 태그는 [`docs/content-taxonomy.md`](docs/content-taxonomy.md)를 기준으로 합니다.

## 로컬 실행

Ruby와 Bundler가 설치된 환경에서 다음 명령을 실행합니다.

```bash
bundle install
bash tools/run.sh
```

프로덕션 빌드와 링크 검사는 다음 명령으로 수행합니다.

```bash
bash tools/test.sh
```

`main` 브랜치에 반영된 변경은 GitHub Actions의 검사를 거쳐 GitHub Pages에 배포됩니다.
