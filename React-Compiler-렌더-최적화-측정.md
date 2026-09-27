# 채팅 리렌더 30회 → 1회

## 측정 방법

한 번의 채팅 인터랙션(메시지 전송 → 목록 갱신) 동안 특정 컴포넌트가 몇 번 렌더되는지를 카운트했습니다.

- 기준 컴포넌트에 렌더 카운터를 두고 React DevTools Profiler + 커밋 로그로 1회 인터랙션당 렌더 횟수를 측정.
- 동일 시나리오를 최적화 전/후로 반복해 `React.memo`, React Compiler 자동 메모이제이션, `LegendList`(`estimatedItemSize`로 오프스크린 측정 회피) 적용 효과를 분리 비교.

렌더 횟수는 DevTools가 기록하는 commit 수로 고정했고, 항목 높이 추정은 `estimatedItemSize` + `ResizeObserver` 실측 보정으로 검증했습니다.

## 측정 결과

컴포넌트 렌더 **30회 → 1회**.

주요 원인은 부모 상태 변경 시 메시지 행 전체 재렌더. `React.memo` 경계 + Compiler 메모이제이션으로 실제 props 변경이 있는 행만 커밋되게 했습니다.

## 측정 화면

- 채팅 화면: `docs/screenshots/chat-room.png` ([repo](https://github.com/cyjoon68/chattea-workspace/tree/develop/docs/screenshots))
- 프로바이더 초기화 계측: [`provider-init-metrics.ts`](https://github.com/ChatTeaDot/chattea-fe/blob/develop/apps/chattea-mobile/src/providers/utils/provider-init-metrics.ts)를 쓰는 `apollo-provider.tsx` 등에서 초기화 비용도 함께 계측
