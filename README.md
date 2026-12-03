# 시험 진행 안내 (GitHub Pages)

시험장 모니터나 프로젝터에 띄우는 단일 페이지 안내 사이트입니다. 별도 빌드 도구 없이 `index.html` 하나로 동작합니다.

## GitHub Pages 배포

1. 이 폴더의 `index.html`과 `README.md`를 GitHub 저장소의 최상위에 올립니다.
2. 저장소에서 **Settings → Pages**로 이동합니다.
3. **Deploy from a branch**를 선택하고 `main` 브랜치의 `/(root)`를 지정해 저장합니다.
4. 잠시 후 표시되는 GitHub Pages 주소로 접속하고, 오른쪽 위 **전체 화면** 버튼을 누릅니다.

## 시험 정보 수정

화면 오른쪽 위 **내용 수정**은 현재 표시 중인 브라우저 화면에만 적용됩니다. 페이지를 새로고침하면 `index.html`에 적힌 기본값으로 돌아갑니다.

GitHub에서 기본 시험 정보를 바꾸려면 `index.html` 아래쪽 `<script>` 안의 `defaults` 값을 수정하고 저장합니다.

```js
const defaults = {
  title: '2026학년도 2학기 종합시험',
  session: '제1교시',
  start: '2026-12-03T09:30',
  end: '2026-12-03T11:30'
};
```

- `title`: 시험명
- `session`: 교시 또는 구분
- `start`, `end`: `YYYY-MM-DDTHH:mm` 형식, 대한민국 표준시 기준
- 유의사항: `index.html`에서 `<ul>` 아래의 `<li>` 문장을 편집

GitHub에 저장하면 Pages가 자동으로 다시 배포합니다. 시험장 PC에서 배포된 페이지를 새로고침하면 변경 내용이 반영됩니다.

## 기능

- 대한민국 표준시를 초 단위로 표시
- 일정에 따라 시작 전 카운트다운, 진행 중 남은 시간, 종료 상태 자동 전환
- 전체 화면 보기
- 반응형 화면 구성
