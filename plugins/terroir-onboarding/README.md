# terroir-onboarding

> Terroir를 처음 시작하는 사람을 위한 **온보딩 진입점 플러그인**.
> 업무 도구·GitHub 연결, 사내 플러그인 설치, 업무 지도(work-map) 등록, Claude 사용량 표시·공통 컨텍스트 설치까지 안내한다.
> 사전 인증 없이 설치할 수 있다.

## 설치

```
/plugin marketplace add VntgCorp/terroir-claude-plugin-public
/plugin install terroir-onboarding@terroir-claude-plugin-public
```

## 자동 업데이트 설정

`/onboarding`을 실행하면 가장 먼저 `terroir-claude-plugin-public`의 사용자 전역 설정을
`autoUpdate: true`로 바꾸고 결과를 안내한다. 「소프트웨어 개발」을 고른 사람이 private 플러그인 설치까지
진행하면 `terroir-claude-plugin`에도 같은 설정을 적용한다. 기존 설정과 마켓플레이스 채널은
보존하며, 설정 실패가 나머지 온보딩을 막지는 않는다.

## 사용

```
온보딩 시작해줘
```

또는 `/onboarding`.

## 업무 지도(work-map)

자주 쓰는 곳을 사용자 폴더의 파일 하나에 모아 두고, 세션마다 Claude 가 그 목차를 먼저 알고 시작하게 한다.

- **파일:** `~/.claude/terroir/work-map.md` (`CLAUDE_CONFIG_DIR` 가 있으면 그 아래 `terroir/work-map.md`). 작업 중인 레포 밖이라 커밋되지 않는다.
- **기본 칸:** 프로필(이메일·자신을 부를 이름·직무 분류·직무) · 지라·컨플루언스 프로젝트 · 자주 쓰는 채널 · 자주 대화하는 사람 · GitHub 프로젝트 · 드라이브 주소 · 규칙 위치. 사용자가 요청하면 칸을 더 만든다.
- **새 세션에서:** Claude 가 지도의 칸 제목과 "언제 읽나"만 먼저 보고, 그 칸에 해당하는 일을 할 때 파일을 열어 값을 읽는다.
- **만들고 고치기:** `/work-map`, 또는 "업무 정보 등록해줘", "지도 고쳐줘", "이것도 지도에 넣어줘". 처음 등록할 때는 저장할 칸을 먼저 고르고, 고른 칸만 입력한다. 일하다 지도에 없는 곳을 알려 주면 Claude 가 저장할지 한 번 묻는다.
- **도구에서 후보 찾기:** 업무 도구 연결 안내에서 연결된 도구(지라·컨플루언스, 메일, 드라이브)로 후보를 찾아 고를 수 있다.
- **방금 연결한 도구:** 온보딩이나 업무 도구 연결 안내를 따라 도구를 새로 연결한 세션에서는 그 도구로 후보를 찾을 수 없다. 다음 세션에 Claude 가 그 도구로 지도 후보를 찾을지 한 번 묻는다.

지도에는 어디에 무엇이 있는지(주소·ID·사람)만 둔다. 일하는 방식·판단·피드백은 Claude Code 메모리에 남긴다.

## Claude 사용량 표시(statusline)

온보딩 중 Claude 사용량 표시 플러그인 [`terroir-statusline`](../terroir-statusline) 을 설치할지 한 번 묻는다. 표시 내용과 설치 조건은 그 플러그인의 README 를 따른다.

- **묻지 않는 경우:** 이미 설치돼 있거나 Claude Code 가 2.1.287 보다 낮으면 묻지 않고 한 줄로 알린다.
- **예전 표시줄 정리:** 설치한 뒤 `settings.json` 의 `statusLine` 이 예전에 공유한 스크립트(`statusline-command.sh`·`.ps1`)를 가리키면 삭제할지 묻는다. 직접 만든 표시줄은 건드리지 않는다.
- **건너뛴 경우:** `claude plugin install terroir-statusline@terroir-claude-plugin-public --scope user` 로 따로 설치한다.

## 공통 컨텍스트(terroir-context)

전 직원 공통 컨텍스트 플러그인 [`terroir-context`](../terroir-context) 는 떼루아 필수 구성 요소다. 사내 안내의 목차를 세션 시작 시 Claude 에 올린다.

- **온보딩 중:** 사용량 표시 다음 단계에서 묻지 않고 설치한다. 이미 설치돼 있으면 건너뛴다.
- **이미 온보딩을 마친 사람:** 세션 시작 훅이 설치 여부를 보고, 없으면 첫 응답 끝에 설치를 묻는다(설치하기 · 다음에 설치). 설치할 때까지 세션마다 한 번 묻는다.
- **직접 설치:** `claude plugin install terroir-context@terroir-claude-plugin-public --scope user`

## 포털 MCP 연결

떼루아 포털 MCP(`terroir-portal-prod`)를 연결할지 온보딩에서 **전원에게** 한 번 묻는다. 피드백(「피드백 보내기」)을 포털 문의로 남기고, 새 프로젝트 생성·배포 설정 때 Claude 가 포털 카탈로그·템플릿을 대신 조회하는 연결이다. 주소·등록 명령의 정본은 [`docs/portal-mcp.md`](docs/portal-mcp.md).

- **등록은 Claude Code 를 다시 켜야 반영된다.** 온보딩은 상태만 알리고, 다시 켜라는 안내는 종료 출력이 한 번만 낸다.
- **첫 사용 시 `/mcp` 에서 회사 계정으로 인증**한다.
- 연결은 온보딩이 소유한다 — 다른 플러그인(피드백 등)은 연결 여부만 보고 안 됐으면 온보딩으로 넘긴다.

## 온보딩 플로우

스킬 간 분기 수준의 전체 흐름이다. 각 스킬의 내부 절차는 해당 SKILL.md가 유일한 진실이다.
시작 인사를 도구 호출보다 먼저 출력하고, Public 자동 업데이트 설정은 모든 분기보다 먼저 실행하고, 그 다음 설치된 것 소개를 1회 출력한다. 온보딩을 완주한 경로의 종착점은
`onboarding`의 공통 종료 출력이다. 조직 접근 승인이 필요한 경로는 종료 출력 없이 대기 상태로
멈췄다가, 승인 후 재개 문구를 받아 `github-connect`로 이어진다.

종료 출력은 두 블록의 조합이다 — 시작 안내(세션에 로드된 스타트 포인트 `terroir-*-guide:*` 스킬 나열, 없으면 설치 여부와 소프트웨어 개발 여부에 따라 자리를 비우거나 안내 한 줄로 대체) + 커넥터 상태별 "할 수 있는 일"(연결/미연결 런타임 확인). 스타트 포인트가 설치된 경로에서는 여기에 마무리 두 줄(`/reload-plugins` 안내 + 리로드 뒤 물어볼 문장)이 따라붙는다. 그 세션에서 포털 MCP(전원 대상)·크롬·Claude Design 연결을 등록했으면 다시 켜야 붙는다는 줄이 하나 더 들어간다 — 포털 MCP 는 「일반」도 연결할 수 있어 이 줄은 설치 분기와 무관하게 붙는다. 스타트 포인트는 private 플러그인이 제공하므로, 추가돼도 이 플러그인의 문서는 바뀌지 않는다. 시작 단계(프로젝트 시작·개발 진행 안내)는 온보딩 범위 밖이다.

```mermaid
flowchart TD
    START(["온보딩 시작<br/>「온보딩 시작해줘」 · /onboarding"])
    HELLO["시작 인사<br/>(도구 호출 전 · 이어받기에서는 생략)"]
    AUTO["마켓플레이스 등록·자동 업데이트<br/>public 자동 업데이트 ON<br/>사내 공유 마켓 등록(설치 0개) · 자동 업데이트 ON<br/>（소프트웨어 개발 여부 무관 · GitHub 불필요）"]
    INTRO["설치된 것 소개<br/>플러그인 4개가 하는 일<br/>(1회 · 이어받기에서는 생략)"]

    PROF["프로필<br/>이메일·자신을 부를 이름"]
    Q1{"소프트웨어 개발 여부·직무 확인<br/>→ 프로필을 업무 지도에 저장"}
    Q2{"업무 도구 연결을<br/>지금 진행할까요?<br/>(화법은 직무에 맞춤)"}
    ENV["env-setup<br/>지라·컨플루언스 / 메일·캘린더·드라이브<br/>연결된 도구에서 지도 후보 찾기"]
    QM{"업무 지도에<br/>등록할까요?"}
    MAP["work-map 스킬<br/>저장할 칸 고르기 → 직접 입력"]
    QS{"Claude 사용량 표시를<br/>설치할까요?<br/>(설치됐거나 버전이 낮으면 묻지 않음)"}
    STL["terroir-statusline 플러그인 설치<br/>예전 statusLine 정리 여부 질문"]
    CTX["terroir-context 플러그인 설치<br/>(묻지 않음 · 설치됐으면 건너뜀)"]
    QP{"포털 MCP 를<br/>연결할까요?<br/>(전원 · 이미 연결됐으면 묻지 않음)"}
    PORTAL["포털 MCP 연결<br/>claude mcp add terroir-portal-prod<br/>(재시작은 종료 출력이 안내)"]
    BR{"소프트웨어 개발 여부로 분기<br/>(다시 묻지 않음)"}
    Q3{"GitHub 계정 보유?"}

    GH["github-connect<br/>계정·Git 연결 → 접근 확인<br/>→ private 플러그인 설치<br/>→ 개발 런타임 셋팅 위임(private 스킬)"]
    OA["org-access-request<br/>가입 안내 → 접근 요청 폼 제출"]
    WAIT(["플랫폼개발팀 승인 대기"])

    END(["공통 종료 출력<br/>「Terroir 온보딩을 마쳤습니다」 완료 선언<br/>+ 시작 안내(로드된 스타트 포인트 나열)<br/>+ 커넥터 상태별 「할 수 있는 일」<br/>+ 리로드 안내(스타트 포인트 설치 시)<br/>+ 「어떤 일을 해볼까요?」 질문"])
    SP["시작 단계 — 스타트 포인트<br/>terroir-*-guide:* 스킬 (private 플러그인 제공)<br/>프로젝트 시작·개발 진행 안내"]
    CM["community-market<br/>/plugin Discover 로 안내 · 고르는 기준 알림<br/>올리기는 GitHub 계정 확인 후 분기<br/>（온보딩이 실행하지 않는다 · 사용자가 부를 때만）"]

    START --> HELLO
    HELLO --> AUTO
    AUTO --> INTRO
    INTRO --> PROF
    PROF --> Q1
    Q1 --> Q2
    Q2 -->|연결하기| ENV
    Q2 -->|건너뛰기| QM
    ENV --> QM
    QM -->|등록하기| MAP
    QM -->|나중에| QS
    MAP --> QS
    QS -->|설치하기| STL
    QS -->|건너뛰기| CTX
    STL --> CTX
    CTX --> QP
    QP -->|연결하기| PORTAL
    QP -->|건너뛰기| BR
    PORTAL --> BR

    BR -->|소프트웨어 개발| Q3
    BR -->|일반| END

    Q3 -->|있음| GH
    Q3 -->|없음| OA
    GH -->|조직·레포 접근 불가| OA
    OA --> WAIT
    WAIT -.->|재개 문구 입력| GH

    GH --> END
    END -.->|시작 안내의 지시 실행<br/>（온보딩 범위 밖）| SP
    END -.->|「사내 공유 마켓」<br/>（등록은 끝난 상태 · 안내가 필요할 때）| CM

    classDef skill fill:#dbeafe,stroke:#2563eb,color:#0b1b3a
    classDef gate fill:#fef3c7,stroke:#d97706,color:#3a2a05
    classDef term fill:#dcfce7,stroke:#16a34a,color:#0a2612
    classDef branch fill:#fef3c7,stroke:#d97706,color:#3a2a05,stroke-dasharray:5 4
    classDef ext fill:#f3f4f6,stroke:#6b7280,color:#1f2937,stroke-dasharray:5 4
    class HELLO,AUTO,INTRO,PROF,ENV,MAP,STL,CTX,PORTAL,GH,OA skill
    class Q1,Q2,QM,QS,QP,Q3 gate
    class BR branch
    class START,END,WAIT term
    class SP,CM ext
```
