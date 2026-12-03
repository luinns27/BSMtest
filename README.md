# 시험 진행 안내 (GitHub Pages)

시험장 모니터나 프로젝터에 띄우는 단일 페이지 안내 사이트입니다. 별도 빌드 도구 없이 `index.html` 하나로 동작합니다.

## GitHub Pages 배포

1. `index.html`과 `README.md`를 GitHub 저장소의 최상위에 올립니다.
2. 저장소의 **Settings → Pages**에서 **Deploy from a branch**를 선택합니다.
3. `main` 브랜치의 `/(root)`를 지정해 저장합니다.
4. 생성된 GitHub Pages 주소를 열고 오른쪽 위 **전체 화면**을 누릅니다.

## GitHub에서 직접 수정

`index.html` 아래쪽 `<script>` 안의 `defaults` 값을 수정하면 시험명과 기본 일정이 바뀝니다. 날짜·시간은 `YYYY-MM-DDTHH:mm` 형식이며 대한민국 표준시 기준입니다.

```js
const defaults = {
  title: '2026학년도 2학기 종합시험',
  start: '2026-12-03T09:30',
  exit: '2026-12-03T10:30',
  end: '2026-12-03T11:30'
};
```

유의사항은 `index.html`의 `<ul>` 아래 `<li>` 문장을 직접 바꾸면 됩니다. GitHub에 저장하면 Pages가 자동으로 다시 배포됩니다. 시험장 PC에서 페이지를 새로고침하면 변경 내용이 반영됩니다.

화면의 **내용 수정**은 현재 화면에만 임시 반영됩니다. 새로고침 후에도 유지할 내용은 GitHub의 `index.html`에서 수정하세요.

## 기능

- 대한민국 표준시 실시간 표시
- 시험 시작, 퇴실 가능, 시험 종료 시각 표시
- 전체 화면 및 반응형 레이아웃
