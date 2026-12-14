# StoreFamily frontend

JSP 화면을 옮기고 있는 Next.js 앱입니다. 프로젝트 전체 설명은 [최상위 README](../README.md)에 있습니다.

```bash
npm install
npm run dev     # http://localhost:3000
npm run build
npm run lint
```

## 데이터

페이지는 `src/lib/api.ts`의 함수로 데이터를 받습니다. 지금은 이 함수들이 `mock-data.ts`와 `schedule-mock.ts`의 예시 데이터를 돌려줍니다. 서버 API가 준비되면 `api.ts` 안을 `fetch`로 바꿉니다. 사이드바의 사용자 정보(`app-shell.tsx`)만 예시 데이터를 직접 읽으니 그때 함께 바꿔야 합니다.

## 폴더

| 경로 | 내용 |
|---|---|
| `src/app` | 페이지. `PlaceholderPage`를 쓰는 곳은 아직 만들지 않은 화면입니다 |
| `src/components/layout` | 사이드바와 모바일 하단 메뉴 |
| `src/components/schedule` | 근무표 화면 |
| `src/components/ui` | 버튼, 카드, 배지 |
| `src/lib` | 타입, 예시 데이터, 데이터 함수 |
