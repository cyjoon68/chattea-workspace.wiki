# 폴링을 버리고 SSE를 택한 이유

## 요구 조건

채팅방에 있는 동안은 새 메시지를 즉시 보여야 했다. 동시에 화면이 비활성인 동안에는 요청이 나가면 안 됐다.

기존 구현은 3초 GraphQL 폴링이었다. 1분당 최대 20회의 HTTP 요청이 나갔고, 새 메시지는 평균 1.5초 늦게 보였다. 화면을 보지 않는 동안에도 요청은 계속 나갔다.

## 구조가 문제였다

폴링은 클라이언트가 계속 물어보는 방식이다. 주기를 줄이면 요청이 늘고, 주기를 늘리면 지연이 늘어난다. '폴링 주기'라는 파라미터로는 두 조건을 동시에 만족할 수 없었다. 수신 구조 자체를 바꿔야 했다.

서버가 메시지를 밀어주는 방식으로 가면서 WebSocket과 SSE를 비교했다. 발송은 이미 GraphQL mutation으로 처리하고 있어서 양방향 채널이 필요 없었다. 수신 전용인 SSE가 프로토콜도 단순하고 재연결 처리도 HTTP 위에서 자연스러웠다. SSE를 택했다.

## 구현

- NestJS에 `Last-Event-ID` 기반 replay 엔드포인트를 만들었다. 재연결 시 마지막으로 받은 이벤트 이후를 다시 보내 유실이 없다.
- React Native에서는 `EventSource` 폴리필로 연결과 재연결을 구현하고, `seq` 기반 중복 제거를 붙였다.
- 연결이 끊기면 3초 폴링으로 되돌아가는 fallback을 뒀다. 네트워크가 불안정해도 메시지를 놓치지 않는다.
- 화면 포커스와 앱 활성 상태에 따라 연결을 붙였다가 뗀다. 안 보는 동안은 연결 자체를 유지하지 않는다.

## 결과

1분당 20회 나가던 폴링 요청은 **0회**가 됐다. 새 메시지는 서버에서 오는 즉시 화면에 반영된다. 유휴 요청도 없다.

## 근거 코드

- `chattea-fe/apps/chattea-mobile/src/features/chat/utils/event-source.ts` — EventSource 폴리필과 재연결, seq 중복 제거
- `chattea-be/src/modules/chat/chat.controller.ts` — SSE와 replay 엔드포인트
- `chattea-be/src/modules/chat/chat.service.ts` — 이벤트 발행
