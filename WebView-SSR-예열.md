# 커뮤니티 화면이 느린 이유를 찾다: 스트리밍 SSR과 WebView 예열

## 왜 WebView였나

ChatTea의 커뮤니티 화면은 네이티브가 아니라 WebView로 만들었다. 이유는 하나다. 앱 심사 주기에 묶이지 않고 커뮤니티를 수정하고 배포하고 싶었기 때문이다. 커뮤니티는 별도의 Vite React 앱으로 분리했고, 네이티브 탭 안에서는 WebView로 그 앱을 띄운다.

문제는 첫 인상이었다. 커뮤니티 탭을 누르면 문서와 데이터를 받는 동안 빈 화면이 보였다. 네이티브의 속도 장점을 버리고 WebView를 택했는데, 사용자에게 빈 화면을 보여주는 선택이 되면 의미가 없었다.

## '느리다'를 측정으로 바꾸기

느리다는 감각만으로는 어느 구간을 고쳐야 하는지 알 수 없었다. 그래서 측정 지점부터 만들었다.

- 탭 포커스 → WebView 마운트 → 로드 시작 → 로드 완료로 구간을 나눴다.
- 웹 쪽 지표는 web-vitals beacon과 수집 엔드포인트를 직접 만들어 받았다.

재어 보니 대기는 두 층에서 나오고 있었다.

첫째, 서버 층이다. SSR 스트림이 쿼리 prefetch가 끝나야 시작됐다. 쿼리가 느리면 셸조차 안 나가는 직렬 구조였다.

둘째, 앱 층이다. 탭을 누른 뒤에야 WebView 프로세스가 올라오고 HTTP 캐시가 차가운 상태로 시작했다. 마운트부터 로드 시작까지가 전체 대기의 대부분이었다.

원인이 다른 층에 있으니 해법도 각각이어야 했다.

## 서버: 셸을 쿼리보다 먼저

Fastify `middlewareMode`는 유지하고 렌더 방식을 `renderToPipeableStream`으로 바꿨다. 핵심은 데이터다. 쿼리가 필요한 구역을 `useSuspenseQuery`와 `<Suspense>` 경계 뒤로 내려서, 쿼리가 끝나기 전에도 셸 HTML이 먼저 나가게 했다.

여기에 `dehydrate`/`HydrationBoundary`를 얹었다. 서버가 이미 받은 쿼리 결과를 클라이언트가 다시 요청하지 않도록 캐시를 통째로 넘기는 방식이다. SSR에서 받은 데이터를 클라이언트가 또 받으면 빈 화면은 사라져도 중복 요청이 남는다.

## 앱: WebView를 미리 띄운다

앱 층의 대기는 WebView가 콜드로 올라오는 시간이었다. 로그인 직후 화면 뒤에서 WebView를 미리 띄워 프로세스와 HTTP 캐시를 예열했다. 사용자가 탭을 누르는 순간 이미 워밍업이 끝난 웹뷰가 부착된다.

## 결과

Android 에뮬레이터에서 Maestro로 콜드 런을 5회 측정했다. 예열 없이는 탭부터 로드 완료까지 중앙값 **554ms**가 걸렸다. 예열 후에는 웹뷰가 진입 즉시 부착되고 콘텐츠 준비는 0ms 수준으로 줄었다.

'셸이 쿼리 완료 전에 먼저 나간다'는 동작은 회귀 테스트로 고정했다. 성능 개선은 재발하기 쉬워서, 청크 순서를 검증하는 테스트를 남겼다.

부수 효과도 있다. 웹 앱이 앱 바이너리와 독립 배포라 커뮤니티 화면 변경을 앱 릴리스 없이 낼 수 있다. 처음 WebView를 택한 이유가 지켜진 것이다.

## 근거 코드

- `chattea-fe/apps/chattea-web/src/app/ssr/stream-react.ts` — 스트리밍 SSR 렌더
- `chattea-fe/apps/chattea-web/test/stream-react.test.ts` — 셸 우선 전송 회귀 테스트
- `chattea-fe/apps/chattea-web/src/app/vitals/` — web-vitals 수집 라우트
- `chattea-fe/apps/chattea-mobile/src/features/community/components/community-webview-prewarm.tsx` — WebView 예열
- `chattea-fe/apps/chattea-mobile/maestro/community-timing.yaml` — 측정 시나리오
