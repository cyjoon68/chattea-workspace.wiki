# WebView SSR과 예열

## 문제

커뮤니티 화면은 WebView로 구현했다. 앱 심사 주기 없이 배포하려는 선택이었는데, WebView에서 데이터를 받는 동안 빈 화면이 보였다. 탭을 누르고 화면이 준비될 때까지 앱 층과 웹 층에서 각각 대기가 발생했다.

## 진단

구간별로 시간을 쪼개 탭 포커, WebView 마운트, load start, load 완료를 측정했다. 웹 쪽에는 web-vitals beacon과 수집 엔드포인트를 둬 서버와 클라이언트 병목을 분리했다. 원인은 두 곳이었다. 서버에서는 SSR 스트림이 쿼리 prefetch가 끝나야 시작됐고, 앱에서는 탭을 누른 뒤 WebView 프로세스와 HTTP 캐시가 차가운 상태로 올라와 마운트부터 load start까지가 대기의 대부분을 차지했다.

## 해결

- 서버: Fastify `middlewareMode`를 유지한 채 `renderToPipeableStream`으로 바꾸고, 쿼리 데이터를 `useSuspenseQuery`와 `<Suspense>` 경계 뒤로 옮겨 셸 HTML을 먼저 흘려보냈다. 같은 데이터를 클라이언트가 다시 요청하지 않도록 `dehydrate`/`HydrationBoundary`로 쿼리 캐시를 넘겼다.
- 앱: 로그인 후 화면 뒤에서 WebView를 미리 띄워 프로세스와 HTTP 캐시를 덥혔다.

## 결과

Android 에뮬레이터에서 Maestro로 5회 콜드 런을 측정했다. 예열 없이 탭-로드 완료 중앙값은 **554ms**였고, 예열 후에는 웹뷰가 즉시 부착돼 콘텐츠 준비 대기가 사실상 0이 됐다. 셸 청크가 쿼리 완료 전에 나가는지는 스트림 회귀 테스트로 고정했다.

## 근거

- `chattea-fe/apps/chattea-web/src/app/ssr/stream-react.ts` — 스트리밍 SSR 렌더
- `chattea-fe/apps/chattea-web/test/stream-react.test.ts` — 셸 우선 전송 회귀 테스트
- `chattea-fe/apps/chattea-web/src/app/vitals/` — web-vitals 수집 라우트
- `chattea-fe/apps/chattea-mobile/src/features/community/components/community-webview-prewarm.tsx` — WebView 예열
- `chattea-fe/apps/chattea-mobile/maestro/community-timing.yaml` — 측정 시나리오
