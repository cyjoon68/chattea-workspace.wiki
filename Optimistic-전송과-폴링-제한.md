# Optimistic 전송과 폴링 제한

## 문제

메시지를 보낼 때 서버 응답을 기다리는 동안 내 메시지가 화면에 안 떴다. 또 백그라운드에서도 폴링이 계속 돌아 유휴 요청이 나갔다.

## 해결

- 전송에는 `optimisticResponse`를 적용해 탭 즉시 말풍선을 렌더하고, 실패 시 롤백되게 했다.
- 폴링은 화면 포커스와 앱 활성 상태일 때만 돌도록 제한했다.

## 근거

- `chattea-fe/apps/chattea-mobile/src/providers/apollo-provider.tsx` — Apollo Client 설정
- `chattea-fe/apps/chattea-mobile/test/apollo-client.test.tsx` — 클라이언트 동작 테스트
