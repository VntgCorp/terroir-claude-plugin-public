# 떼루아에 묻고 요청하는 곳

떼루아에 질문 · 요청 · 제안을 할 때 읽는 문서입니다. 다른 문서는 문의 방법을 따로 적지 않고 이 문서를 가리킵니다.

## 1. 하려는 일별로 보내는 곳

보내는 곳은 하려는 일마다 다릅니다.

| 하려는 일 | 포털 화면 | Claude Code |
| --- | --- | --- |
| 질문 · 오류 · 기능 개선 요청 | 왼쪽 메뉴 「내 문의」 → [문의하기](https://terroir.vntgcorp.com/inquiries/new) | terroir-feedback 의 「피드백 보내기」 또는 포털 MCP `create-inquiry` |
| DB 발급 · DB 후속 요청 · 알림 채널 연결 | 그 프로젝트 화면의 「DB 추가」 · 「후속 요청」 · 「알림 채널 연결」 버튼 | 포털 MCP `request-resource` |
| 남긴 문의의 진행 보기 · 글 더하기 | 「내 문의」 → 문의 상세 | 포털 MCP `list-my-inquiries` · `get-inquiry` · `add-inquiry-post` |
| VNTG GitHub 조직 계정 신청 | 문의로 받지 않습니다 — [GitHub 계정 신청](github-account-request.md)의 신청 폼 | 같음 |

어디서 보내도 문의 번호(예: `Q-1024`)가 붙습니다. 진행 상황은 「내 문의」에서 접수 → 진행 중 → 완료로 보고, 접수 · 답변 · 완료 때 Google Chat DM(1:1 메시지)으로도 받습니다. DM 알림은 문의마다 끌 수 있습니다.

## 2. 남길 때 알아 둘 것

- 같은 건에 더할 내용이 있으면 새 문의를 만들지 않고 그 문의에 글을 더합니다.
- 자원 요청은 접수 전에 확인을 거칩니다. 같은 대상으로 진행 중인 요청이 있으면 새로 받지 않고 그 문의로 안내합니다. 같은 애플리케이션 · 환경에 DB 가 이미 있으면 DB 후속 요청으로 안내합니다.
- 알림 채널 연결은 그 프로젝트의 환경 설정을 바꿀 권한이 있는 사람만 요청할 수 있습니다.
- 「문의 권한이 없어요」가 나오면 회사 Google 계정으로 포털에 다시 로그인합니다. GitHub 계정이 없어도 문의할 수 있습니다.

## 3. Claude Code 에서 남기려면

Claude Code 에서 남긴 피드백 · 문의 · 자원 요청은 떼루아 포털 MCP(`terroir-portal-prod`)를 거쳐 포털에 들어갑니다. 연결은 [포털 MCP 연결](https://github.com/VntgCorp/terroir-claude-plugin-public/blob/main/plugins/terroir-onboarding/docs/portal-mcp.md) 절차를 한 번 따르고, Claude Code 를 다시 시작한 뒤 `/mcp` 에서 회사 계정으로 인증합니다.

terroir-feedback 플러그인은 1.1.0 부터 「피드백 보내기」를 포털 문의로 남깁니다. 설치돼 있지 않으면 `claude plugin install terroir-feedback@terroir-claude-plugin-public --scope user` 로 설치하고 그 전 버전을 쓰고 있다면 업데이트합니다.

## 4. 포털을 쓸 수 없을 때

포털이 열리지 않거나 로그인이 진행되지 않으면 [물어보살 스페이스](https://chat.google.com/room/AAQA6AZNGHU?cls=7)에 알려 주세요. 이 경우에만 씁니다. 권한 문제(「문의 권한이 없어요」)는 2절을 따릅니다.

## 5. 더 이상 문의 창구가 아닌 곳

물어보살 스페이스 · 포털 오른쪽 아래 「이슈 리포트」 버튼 · 피드백 스페이스 · DB 요청 방은 문의 창구가 아닙니다. 지난 글은 남아 있고 떼루아 공지는 물어보살 스페이스에 계속 올라옵니다.

## AI 어시스턴트가 지키는 규칙

- 사용자가 떼루아 질문을 어디에 남기는지, 오류를 어디에 알리는지 물으면 1절의 보내는 곳을 안내합니다. 물어보살 스페이스나 다른 채팅방을 문의처로 안내하지 않습니다. 포털을 쓸 수 없을 때만 4절을 따릅니다.
- 사용자가 지금 대화에서 겪은 떼루아 문제를 남기려 하면 terroir-feedback 의 「피드백 보내기」를 권합니다. 설치돼 있지 않으면 포털 「문의하기」를 안내합니다.
- DB 발급 · DB 후속 요청 · 알림 채널 연결은 질문이 아니라 자원 요청입니다. 그 프로젝트 화면의 버튼이나 포털 MCP `request-resource` 로 안내합니다. `create-inquiry` 로 남기지 않습니다.
- 포털 MCP(`terroir-portal-prod`) 도구가 보이지 않으면 1절의 포털 화면 경로를 안내합니다. 대화로 남기고 싶어 하면 3절의 연결 방법을 안내합니다.
