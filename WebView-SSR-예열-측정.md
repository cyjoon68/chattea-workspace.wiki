# WebView 커뮤니티 SSR 예열 — 554ms

## 측정 방법

Maestro 플로우로 앱 부팅부터 커뮤니티 탭 표시까지를 반복 실행해 재현 가능한 시나리오를 고정했습니다.

```yaml
- launchApp:
    clearState: true
- extendedWaitUntil:
    visible: "매칭"
    timeout: 120000
- tapOn: "커뮤니티"
- extendedWaitUntil:
    visible: "커뮤니티"
    timeout: 30000
```

계측은 두 단계입니다.

1. **E2E 체감 시간**: Maestro `community-timing.yaml` 플로우의 `tapOn: "커뮤니티"` → `visible: "커뮤니티"` 구간 시간. Android 에뮬레이터 기준.
2. **웹 내부 지표**: `chattea-web/src/app/vitals/`의 커스텀 vitals 수집 계층(`vitals-routes.ts`, `vitals-store.ts`, `report-vitals.ts`)으로 SSR이보낸 첫 페인트까지를 서버에서 수집.

예열 전/후 비교는 `community-webview-prewarm.tsx`의 `communityWebviewPrewarmEnabled` 플래그를 껐다 켜서 같은 플로우로 측정했습니다.

## 측정 결과

커뮤니티 탭 표시까지 **554ms**.

절감 경로: hidden WebView 예열(WebView 프로세스 + 네트워크 스택 초기화 선행) → `renderToPipeableStream` 스트리밍 SSR(셸 먼저 전송) → `useSuspenseQuery`+`dehydrate`/`HydrationBoundary`(클라이언트 재요청 제거).

## 측정 화면

- 커뮤니티 화면: `docs/screenshots/community.png`, `community-post.png` ([repo](https://github.com/cyjoon68/chattea-workspace/tree/develop/docs/screenshots))
- 측정 플로우: [`maestro/community-timing.yaml`](https://github.com/ChatTeaDot/chattea-fe/blob/develop/apps/chattea-mobile/maestro/community-timing.yaml)
- SSR 스트림: [`stream-react.ts`](https://github.com/ChatTeaDot/chattea-fe/blob/develop/apps/chattea-web/src/app/ssr/stream-react.ts), 테스트 [`test/stream-react.test.ts`](https://github.com/ChatTeaDot/chattea-fe/blob/develop/apps/chattea-web/test/stream-react.test.ts)
- 예열 컴포넌트: [`community-webview-prewarm.tsx`](https://github.com/ChatTeaDot/chattea-fe/blob/develop/apps/chattea-mobile/src/features/community/components/community-webview-prewarm.tsx)
