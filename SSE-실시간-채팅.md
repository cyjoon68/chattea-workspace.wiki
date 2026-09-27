# SSE 실시간 채팅

## 문제

채팅방에 들어오면 새 메시지를 즉시 보여야 하고, 화면이 비활성인 동안에는 요청이 나가지 않아야 했다. 3초 GraphQL 폴링은 1분당 20회의 HTTP 요청을 만들고 새 메시지는 평균 1.5초 늦게 보였다.

## 판단

발송은 이미 GraphQL mutation을 타고 있어 양방향 WebSocket이 필요 없었다. 서버→클라이언트 단방향 실시간만 더하면 되는 구조라 SSE를 택했다.

## 해결

- NestJS에 `Last-Event-ID` 기반 replay 엔드포인트를 만들어 재연결 시 유실 없이 이어 받게 했다.
- React Native에는 `EventSource` 폴리필로 연결과 재연결을 구현하고 `seq` 기반 중복 제거를 붙였다.
- 연결이 끊기면 3초 폴링으로 돌아가는 fallback을 뒀다.
- 화면 포커스와 앱 활성 상태에 따라 연결을 붙였다가 떼서 유휴 요청을 없앴다.

## 결과

폴링 요청은 1분당 **20회에서 0회**로 줄었고, 새 메시지는 서버에서 오는 즉시 화면에 반영된다.

## 근거

- `chattea-fe/apps/chattea-mobile/src/features/chat/utils/event-source.ts` — EventSource 폴리필과 재연결
- `chattea-be/src/modules/chat/chat.controller.ts` — SSE/replay 엔드포인트
- `chattea-be/src/modules/chat/chat.service.ts` — 이벤트 발행
