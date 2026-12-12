# juyeon120.github.io

Hugo + PaperMod 블로그. `main`에 push하면 GitHub Actions가 빌드해 https://juyeon120.github.io 에 배포한다.

## 글 쓰기

```powershell
hugo new content posts/파일-이름.md   # 파일 이름이 주소가 된다: /posts/파일-이름/
hugo server -D                        # http://localhost:1313 미리보기 (-D: 초안 포함)
```

- 새 글은 `draft: true`로 생긴다. 발행할 때 `false`로 바꾸고 push한다.
- 한 번 발행한 글의 파일 이름은 바꾸지 않는다 (주소가 바뀐다).

## 클론할 때

테마가 서브모듈이라 `git clone --recurse-submodules`로 받는다.
