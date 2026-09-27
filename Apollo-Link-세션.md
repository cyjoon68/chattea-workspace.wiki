# Apollo Link 세션 관리

## 문제

토큰 갱신과 로그아웃이 겹치면 만료된 토큰으로 요청이 나가거나, 새 세션에 이전 사용자의 캐시 데이터가 남는 문제가 있었다.

## 해결

Apollo Link 계층에서 토큰 갱신을 한 곳으로 모아 직렬화했다. 세션이 바뀌면 캐시를 리셋해 사용자 간 데이터가 섞이지 않게 했다.

## 근거

- `chattea-fe/apps/chattea-mobile/src/providers/apollo-provider.tsx` — Link 체인과 캐시 리셋
- `chattea-fe/apps/chattea-mobile/test/apollo-client.test.tsx` — 갱신 직렬화 테스트
