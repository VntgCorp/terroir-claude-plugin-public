# 회사 정보를 두는 곳

회사 정보를 GitHub 에 올릴 때 읽는 문서입니다.

회사 정보는 VNTG GitHub 조직(`VntgCorp`)의 레포에만 둡니다. 개인 계정의 레포에는 공개든 비공개든 두지 않습니다.

## 1. 회사 정보

회사 일을 하며 만들었거나 받은 것은 모두 회사 정보입니다. 코드만이 아닙니다.

- 회사 일로 만든 소스 코드와 설정 파일
- 설계서 · 기획 문서 · 회의 기록
- 취업 규칙 같은 사내 규정과 사내 공지
- 고객사에서 받았거나 고객사를 위해 만든 자료 — 소스 코드 · DB 설계서 · 데이터

## 2. 두는 곳

| 하려는 일 | 하는 곳 |
|---|---|
| 회사 일로 새 레포를 만든다 | `VntgCorp` 조직에 만듭니다. 조직 멤버는 누구나 조직에 레포를 만들 수 있습니다 |
| 회사 레포를 고쳐 보려고 포크한다 | 포크하지 않고 그 레포에 브랜치를 만듭니다. 쓰기 권한이 없으면 그 레포 관리자에게 권한을 요청합니다 |
| 회사 일을 개인 레포에서 시작했다 | 조직으로 옮깁니다 — 「4. 이미 개인 레포에 둔 경우」 |

- 레포 주인이 `VntgCorp` 가 아니면 개인 레포입니다. 주소가 `github.com/VntgCorp/…` 인지 봅니다.
- 개인 레포는 비공개여도 안 됩니다.
- 회사 레포를 포크하면 포크한 레포는 개인 계정 아래에 생깁니다. 포크도 개인 레포입니다.

## 3. 개인 레포에 두면 안 되는 이유

- **회사가 관리할 수 없습니다.** 누가 볼 수 있는지 정하고, 누가 무엇을 했는지 기록을 보고, 퇴사할 때 접근을 거두는 일은 조직 레포에서만 할 수 있습니다.
- **비공개는 설정 하나로 공개가 됩니다.** 실수로 공개로 바꾸거나 공개인 줄 모르고 올리면 그때부터 누구나 봅니다.
- **기준도 같습니다.** GitHub 은 조직이 소유한 레포에서 함께 일하고 개인이 소유한 레포에서 함께 일하는 것은 줄이라고 권합니다. 정보보호 인증 기준(ISO/IEC 27001 · ISMS-P)도 소스 코드는 허가받은 사람만 접근하도록 관리하라고 요구합니다.

실제로 일어난 일입니다.

- 토요타 — 협력사가 실수로 공개 레포에 올린 소스 코드에 고객 정보 서버의 접근 키가 들어 있었습니다. 고객 이메일 약 30만 건이 5년 가까이 노출될 수 있는 상태였습니다(2022년 공개).
- 당근 — 직원이 개인 GitHub 계정으로 일하자 포크가 개인 계정 아래에 남고, 계정만 보고는 누구인지 알 수 없었습니다. 개인 소유 계정으로는 근본적으로 풀리지 않는다고 보고 회사가 관리하는 계정으로 옮겼습니다(2026년 발표).

## 4. 이미 개인 레포에 둔 경우

1. 계속 쓸 레포면 조직으로 옮깁니다. 레포의 Settings → General → Danger Zone → Transfer ownership 에서 `VntgCorp` 를 고릅니다. 이슈 · PR · 커밋 기록이 함께 옮겨집니다.
2. 더 쓰지 않을 레포면 지웁니다. 회사 레포를 포크한 레포도 지웁니다.
3. 공개된 적이 있는 레포에 키 · 토큰 · 비밀번호가 들어 있었다면 옮기거나 지운 것과 별도로 그 값을 바꿉니다. 한 번 공개된 값은 지워도 이미 누군가 받아 갔을 수 있습니다.
4. 옮기기가 막히거나 회사 정보인지 판단이 서지 않으면 [플랫폼 개발팀 문의 채널](https://chat.google.com/room/AAQA6AZNGHU?cls=7)에 물어 주세요.

## AI 어시스턴트가 지키는 규칙

- 개인 계정에 레포를 만들거나, 개인 레포로 push 하거나, 회사 레포를 개인 계정으로 포크하려는 요청을 받으면 올리는 내용이 회사 정보인지 먼저 봅니다. 레포 주인은 `git remote -v` 의 주소나 `gh repo create` 에 넘긴 이름의 앞부분으로 확인합니다.
- 회사 정보면 진행하기 전에 이 문서의 기준을 알리고 `VntgCorp` 조직 레포를 안내합니다.
- 회사 정보인지 판단이 서지 않으면 사용자에게 묻습니다. 사용자가 회사 정보가 아니라고 하면 그대로 진행합니다.
- 회사 정보가 든 개인 레포를 비공개로 바꾸는 것으로 끝내지 않습니다. 「4. 이미 개인 레포에 둔 경우」대로 옮기거나 지우도록 안내합니다.

## 참고자료

- [GitHub — Best practices for enterprises](https://docs.github.com/en/enterprise-cloud@latest/admin/overview/best-practices-for-enterprises) — 조직 소유 레포에서 협업하기
- [GitHub — Transferring a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository) — 개인 레포를 조직으로 옮기기
- [ISO/IEC 27001:2022 부속서 A 8.4 소스 코드 접근](https://www.isms.online/iso-27001/annex-a-2022/8-4-access-to-source-code-2022/) · [ISMS-P 인증 기준 2.8.5 소스 프로그램 관리](https://itwiki.kr/w/ISMS-P_%EC%9D%B8%EC%A6%9D_%EA%B8%B0%EC%A4%80_2.8.5.%EC%86%8C%EC%8A%A4_%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8_%EA%B4%80%EB%A6%AC)
- [Computer Weekly — Contractor left Toyota source code exposed for five years](https://www.computerweekly.com/news/252525929/Contractor-left-Toyota-source-code-exposed-for-five-years)
- [2026 당근 빌더 밋업 — 우리는 왜 GitHub에서 GitHub로 옮겼나](https://www.youtube.com/watch?v=yRZ3MFZjwVc)
