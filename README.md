# 국제개발협력 진로 유형테스트

제주국제개발협력센터의 국제개발협력 진로 유형테스트(10문항, 5가지 유형)입니다.
별도 서버 없이 GitHub Pages로 배포할 수 있는 정적 웹페이지입니다.

## 파일 구성

```
index.html     테스트 페이지 (질문·결과·결과 저장 기능 포함)
img/           시작 이미지, 로고, 질문 이미지(q1~q10), 결과 유형 이미지(A~E)
.nojekyll      GitHub Pages가 파일을 그대로 올리도록 하는 설정 파일
```

## GitHub Pages 배포 방법

1. GitHub에 로그인한 뒤 오른쪽 위 **+ → New repository**를 누릅니다.
2. 저장소 이름을 정하고(예: `career-test`) **Public**으로 선택한 뒤 **Create repository**를 누릅니다.
3. 저장소 화면에서 **uploading an existing file**(또는 **Add file → Upload files**)을 누릅니다.
4. 압축을 푼 폴더 안의 내용(`index.html`, `img` 폴더, `README.md`)을 끌어다 놓고 **Commit changes**를 누릅니다.
   - `.nojekyll`은 숨김 파일이라 보이지 않을 수 있습니다. 올라가지 않아도 동작에는 문제가 없습니다.
5. 저장소의 **Settings → Pages**로 이동합니다.
6. **Build and deployment**의 Source를 **Deploy from a branch**로, Branch를 **main / (root)**로 선택하고 **Save**를 누릅니다.
7. 1~2분 뒤 같은 화면 위쪽에 주소가 표시됩니다.
   - 형식: `https://<GitHub 아이디>.github.io/<저장소 이름>/`

## 내용 수정

- 질문, 결과 유형 설명, SNS 링크는 `index.html` 안의 `Q`, `TYPES`, `SNS` 항목에서 고칠 수 있습니다.
- 질문 이미지는 `img/q1.jpg`~`img/q10.jpg`를 같은 이름의 파일로 바꾸면 됩니다. 권장 크기는 1200×600px(가로 2 : 세로 1)입니다.
- 결과 이미지는 `img/A.jpg`~`img/E.jpg`입니다.
- GitHub에서 파일을 고쳐 커밋하면 1~2분 안에 사이트에 반영됩니다.

## 결과 저장하기

- 휴대폰: 공유 화면이 열리며, **이미지 저장**을 누르면 사진첩에 저장됩니다.
- 컴퓨터: PNG 파일로 바로 내려받아집니다.
- 위 방법이 안 되는 환경에서는 결과 이미지가 화면에 뜨고, 길게 눌러 저장할 수 있습니다.
