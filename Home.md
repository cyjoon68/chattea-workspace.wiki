# ChatTea — 기술 결정과 근거

React Native(Expo) + GraphQL 커뮤니티/채팅 앱의 기술 결정을 측정과 코드 근거로 정리한 문서.

- [WebView SSR과 예열](WebView-SSR-예열) — 커뮤니티 화면 첫 표시 대기 554ms를 없앤 과정
- [React Compiler와 렌더 최적화](React-Compiler-렌더-최적화) — 행 렌더 30회 → 1회
- [SSE 실시간 채팅](SSE-실시간-채팅) — 폴링 20회/분 → 0회
- [Apollo Link 세션 관리](Apollo-Link-세션) — 토큰 갱신 직렬화와 캐시 리셋
- [커서 페이지네이션 계약](커서-페이지네이션-계약) — before 커서와 배포 순서 맞추기
- [Optimistic 전송과 폴링 제한](Optimistic-전송과-폴링-제한) — 즉시 반영과 유휴 요청 제거

## 저장소

- FE: https://github.com/ChatTeaDot/chattea-fe
- BE: https://github.com/ChatTeaDot/chattea-be
- Workspace: https://github.com/cyjoon68/chattea-workspace
