# 시험 진행 안내 (GitHub Pages)

시험장 모니터나 프로젝터에 띄우는 단일 페이지 안내 사이트입니다. 별도 빌드 도구 없이 `index.html` 하나로 동작합니다.

## GitHub Pages 배포

1. `index.html`과 `README.md`를 GitHub 저장소의 최상위에 올립니다.
2. 저장소의 **Settings → Pages**에서 **Deploy from a branch**를 선택합니다.
3. `main` 브랜치의 `/(root)`를 지정해 저장합니다.

## GitHub에서 직접 수정

`index.html`의 `<script>` 안에 있는 `defaults` 값을 편집하면 기본 시험 정보가 바뀝니다.

```js
const defaults = {
  title: '2026학년도 2학기 BSM 수학 2',
  courseCode: '0000',
  professor: '000',
  start: '2026-12-16T17:10',
  exit: '2026-12-16T18:00~2026-12-16T18:15',
  end: '2026-12-16T18:20'
};
```

날짜와 시간은 대한민국 표준시 기준입니다. `exit`은 `퇴실 가능 시작 시각~퇴실 가능 종료 시각` 형식으로 입력합니다. 유의사항은 `<ul>` 아래의 `<li>` 문장을 편집하면 됩니다. 마지막 강조 문구의 `important-rule` 클래스는 파란색 굵은 글씨를 적용하므로 유지하세요.

화면의 **내용 수정**에서 시험명, 과목코드, 담당교수, 시험 시작·종료 시각과 퇴실 가능 시간 범위를 입력할 수 있습니다. 이 변경은 현재 화면에만 적용되며, 새로고침 후에도 유지할 내용은 GitHub의 `index.html`에서 수정하세요.

GitHub에 저장하면 Pages가 다시 배포됩니다. 시험장 PC에서 페이지를 새로고침하면 반영됩니다.
