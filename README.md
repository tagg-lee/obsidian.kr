# Hugo 블로그

이 저장소는 Hugo와 PaperMod 테마를 사용하여 만든 정적 블로그입니다.

## 기능

- PaperMod 테마
- 다크 모드 지원
- 검색 기능
- 태그 및 카테고리
- RSS 피드
- GitHub Actions를 통한 자동 배포

## 로컬에서 실행하기

### 사전 요구사항

- [Hugo Extended](https://gohugo.io/installation/) (v0.134.3 이상)

### 실행 방법

```bash
# 저장소 클론
git clone https://github.com/tagg-lee/obsidian.kr.git
cd obsidian.kr

# 서브모듈 초기화 (테마)
git submodule update --init --recursive

# 개발 서버 실행
hugo server -D
```

브라우저에서 `http://localhost:1313`을 열어 블로그를 확인하세요.

## 새 포스트 작성하기

```bash
hugo new posts/my-new-post.md
```

`content/posts/` 디렉토리에 새 마크다운 파일이 생성됩니다.

## 배포

이 블로그는 GitHub Actions를 통해 자동으로 GitHub Pages에 배포됩니다.

### 설정 방법

1. GitHub 저장소 설정에서 **Settings > Pages**로 이동
2. **Source**를 **GitHub Actions**로 설정
3. `main` 브랜치에 푸시하면 자동으로 빌드 및 배포됩니다

## 커스터마이징

- `hugo.toml`: 사이트 설정 및 메뉴 구성
- `content/`: 블로그 포스트 및 페이지
- `static/`: 정적 파일 (이미지, CSS, JS 등)

## 라이선스

이 프로젝트는 MIT 라이선스를 따릅니다.
