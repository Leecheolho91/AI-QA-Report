# QA-Report

Claude Code로 Android 원티드 앱을 탐색해서 QA 업무 전체를 가상으로 진행해 보는 프로젝트입니다.
기획서 작성, 이슈 등록, 테스트 케이스 도출, QA 결과보고서 작성까지 한 흐름으로 이어집니다.

```
앱 탐색 ──▶ 기획서(Confluence) ──┬──▶ 테스트 케이스(CSV → Google Sheets)
                                 └──▶ QA 이슈(Jira 에픽 + 버그티켓)
                                                │
               에픽 + 기획서 + TC ──────────────┴──▶ QA 결과보고서(Confluence)
```

## 사용 도구

| 용도 | 도구 |
| --- | --- |
| 앱 탐색 | Appium MCP (adb로 연결한 Android 디바이스) |
| 기획서 / 보고서 | Confluence (라이브 문서) |
| 이슈 등록 | Jira |
| 테스트 케이스 | Google Sheets (Google Drive MCP) |
| 이미지 첨부 | Confluence REST API (MCP로는 첨부할 수 없음) |

## 스킬

Claude Code에서 `/스킬이름`으로 실행합니다. 각 스킬의 세부 규칙은 `.claude/skills/<스킬>/rules.md`에 있습니다.

| 순서 | 스킬 | 입력 | 결과 |
| --- | --- | --- | --- |
| 1 | `/reverse-planning` | 디바이스와 앱 선택 | 앱을 탐색한 뒤, 고른 기능의 기획서를 Confluence에 작성 |
| 2 | `/create-TestCase` | 기획서 링크 | `TC/TC_{기획서 제목}_{YYYYMMDD}.csv` 생성 (Google Sheets로 직접 가져오기) |
| 3 | `/create-Jira-issue` | 기획서 링크, TC 링크 | `QA-Team` 프로젝트에 에픽(`QA-2`)과 버그티켓(`QA-3` ~ `QA-15`) 작성 |
| 4 | `/create-Report` | 에픽 링크, 기획서 링크, TC 링크 | 지표를 계산해서 QA 결과보고서를 Confluence에 작성 |

- 스킬을 실행할 때마다 링크 같은 입력값을 다시 묻습니다. 이전 실행에서 받은 값은 재사용하지 않습니다.
- 각 스킬은 시작 전에 필요한 MCP 도구와 Node 버전을 점검하고, 점검에 실패하면 중단합니다.
- TC의 `AND` 열(테스트 결과)은 비워둔 채로 생성됩니다. 보고서를 만들기 전에 사용자가 직접 채웁니다.

## 준비

1. **MCP 서버 연결**: Atlassian, Google Drive, Appium MCP를 Claude Code에 연결합니다.
2. **Android 디바이스**: adb로 디바이스를 연결하고 원티드 앱을 설치합니다.
3. **Atlassian 인증 정보**: `.claude/.env.example`을 프로젝트 루트에 `.env`로 복사한 뒤 값을 채웁니다.
   ```
   ATLASSIAN_SITE=your-site.atlassian.net
   ATLASSIAN_EMAIL=you@example.com
   ATLASSIAN_API_TOKEN=
   ```
   API 토큰은 https://id.atlassian.com/manage-profile/security/api-tokens 에서 발급합니다.
   `.env`는 공유하거나 커밋하지 않습니다.

## 디렉터리 구조

```
QA-Report/
├── .claude/
│   ├── CLAUDE.md          # 프로젝트 목적과 작업 규칙
│   ├── .env.example       # Atlassian 인증 정보 템플릿
│   └── skills/
│       ├── reverse-planning/
│       ├── create-TestCase/
│       ├── create-Jira-issue/
│       └── create-Report/
├── TC/                    # 생성된 테스트 케이스 CSV
└── .env                   # Atlassian 인증 정보 (직접 생성)
```

## 작업 규칙

자세한 내용은 `.claude/CLAUDE.md`에 있습니다. 핵심만 정리하면 다음과 같습니다.

- 앱을 탐색할 때 계정 데이터(회원정보, 이력서 등)를 수정하지 않고, 입사지원, 소셜 게시글 작성, 팔로우, 교육/이벤트 신청도 하지 않습니다.
- 조회되지 않은 값은 추측해서 채우지 않고 "데이터 없음"으로 표기하거나 비워둡니다.
- 따로 요청하지 않으면 Jira 이슈를 수정하거나 상태를 바꾸지 않습니다.
- API 토큰은 화면, 로그, 산출물 어디에도 남기지 않습니다.
