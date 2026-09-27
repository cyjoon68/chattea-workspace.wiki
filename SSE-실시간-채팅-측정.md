# 채팅 폴링 20회/분 → 0회

## 측정 방법

채팅방 진입 후 1분간 클라이언트가 발생시키는 네트워크 요청 수를 카운트했습니다.

- 기존: React Query `refetchInterval` 폴링으로 분당 약 20회의 REST 요청.
- 전환 후: SSE(`GET /api/chat/:roomId/stream`) 1연결 유지, 서버 push만 수신 → 폴링 요청 0.
- 재연결 정합성: `Last-Event-ID` 헤더로 마지막 수신 이벤트 이후 구간을 서버가 리플레이(`SSE_REPLAY_LIMIT=100`, `chat.controller.ts`의 `loadReplay`). 커서가 무효하면 `MESSAGE_CURSOR_INVALID`를 받아 최신 100개로 폴백.
- `seq` 기반 중복 제거와 화면 비활성 시 연결 해제(포커스/백그라운드)도 같은 시나리오로 확인.

## 측정 결과

폴링 요청 **분당 20회 → 0회**. 실시간 수신은 SSE push로 유지.

## 측정 화면

- 채팅 화면: `docs/screenshots/chat-room.png`, `rooms.png` ([repo](https://github.com/cyjoon68/chattea-workspace/tree/develop/docs/screenshots))
- 서버 SSE+리플레이: [`chat.controller.ts`](https://github.com/ChatTeaDot/chattea-be/blob/develop/src/modules/chat/chat.controller.ts)
- 클라이언트 EventSource 폴리필(RN에 EventSource 없어 XHR 기반 직접 구현): [`event-source.ts`](https://github.com/ChatTeaDot/chattea-fe/blob/develop/apps/chattea-mobile/src/features/chat/utils/event-source.ts)
