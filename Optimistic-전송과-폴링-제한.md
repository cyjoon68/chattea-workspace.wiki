# 보낸 메시지가 바로 안 뜨는 이유

## 두 가지 불편

메시지를 내면 서버 응답이 올 때까지 내 메시지가 화면에 안 떴다. 보낸 사람이 가장 먼저 확인하고 싶은 게 자기 메시지인데, 응답을 기다리는 그 시간이 비어 보였다.

반대로 보지 않을 때는 요청이 계속 나갔다. 백그라운드에서도 폴링이 돌아 데이터와 배터리를 썼다.

## 해결

전송에는 `optimisticResponse`를 적용했다. 탭하는 순간 임시 말풍선을 렌더하고, 성공하면 서버 응답으로 교체하고, 실패하면 롤백한다. 사용자는 응답 시간이 아니라 즉시 반응을 본다.

폴링은 화면 포커스와 앱 활성 상태일 때만 돌도록 제한했다. 화면을 보지 않는 동안 요청이 나가는 이유가 없었다.

## 근거 코드

- `chattea-fe/apps/chattea-mobile/src/providers/apollo-provider.tsx` — Apollo Client 설정
- `chattea-fe/apps/chattea-mobile/test/apollo-client.test.tsx` — 클라이언트 동작 테스트
