# Intrix GEO MCP: AI 검색 최적화(GEO) 개선 과제를 Claude·ChatGPT에서 진행하는 원격 MCP 서버

**인트릭스 GEO MCP**는 AI 답변 측정에서 나온 개선 과제를 Claude·ChatGPT 같은 AI 앱 안으로 불러와, 홈페이지 수정안과 외부 채널 초안을 함께 쓰고 완료를 기록하는 원격 MCP 서버입니다. 인트릭스(intrix.kr)는 ChatGPT·Gemini 4종(구독자·일반 이용자)에서 질문마다 5회 반복 측정해 우리 회사가 추천·인용되는지, 빠졌다면 어디서 막혔는지 찾고 먼저 고칠 과제를 냅니다. 이 MCP는 그 과제를 측정, 과제, 초안, 완료 보고, 다음 측정 재확인으로 잇는 GEO 자동화 도구입니다.

- MCP 주소: `https://intrix.kr/api/mcp` (OAuth, 인트릭스 고객 대시보드 계정)
- 도구: `list_tasks`(과제 목록), `next_task`(다음 과제와 작업 지시서), `save_company_facts`(확인된 회사 정보 저장), `report_done`(게시 주소로 완료 보고), `task_results`(완료 과제의 전후 측정 결과), `list_brands`(여러 브랜드 계정)
- 대상: 인트릭스 정기 비교 고객. 안내 https://intrix.kr/claude-connector , 가격 https://intrix.kr/pricing

**Intrix GEO MCP** is a remote MCP server that brings generative engine optimization (GEO) tasks from Intrix AI-answer measurement into AI apps such as Claude and ChatGPT. It drafts website fixes and external-channel content for each task, records completion with the published URL, and lets the next measurement recheck the result. Endpoint: `https://intrix.kr/api/mcp` (OAuth with an Intrix customer account). Tools: `list_tasks`, `next_task`, `save_company_facts`, `report_done`, `task_results`, `list_brands`.

## Claude 플러그인 / Claude plugin

정기 비교 고객이 Claude에서 인트릭스 홈페이지 과제와 외부 채널 초안을 진행하고 게시 뒤 결과를 확인하는 플러그인입니다.

Claude Code 설치:

```sh
claude plugin marketplace add intrix-geo/intrix-claude-plugin
claude plugin install intrix@intrix-marketplace
```

새 세션에서 `/mcp`로 Intrix를 선택하고 연결한 뒤, 브라우저에서 인트릭스 고객 계정으로 로그인해 허용합니다. `/intrix:intrix-task`로 시작합니다. 초안 확인과 수정 허락, 수정 결과 확인을 거치며 배포는 고객이 합니다. 실제 게시 뒤 주소를 알려 주면 완료를 기록합니다.

Cowork와 claude.ai에서는 Customize > Plugins > Add > Upload plugin에서 `plugins/intrix` 폴더를 ZIP으로 묶어 설치하고, 플러그인의 Connectors 탭에서 Intrix를 연결합니다. 세 환경 모두 스킬을 로드합니다. 고정 주소 원격 MCP는 Code에서 로드되고, Cowork와 claude.ai에서는 Connectors 탭에서 연결해야 동작합니다. Code 명령줄 설치는 계정의 Cowork·claude.ai로 동기화되지 않습니다.

For Intrix regular comparison customers, this plugin helps draft homepage and external channel content and review results after publication.

Run the two installation commands above in Claude Code. Start a new Claude Code session, select Intrix in `/mcp`, and authorize your Intrix customer account in the browser. Run `/intrix:intrix-task`. Review the draft, approve repository edits, and confirm the changes. You handle deployment. Share the actual published URL afterward to record completion.

For Cowork or claude.ai, ZIP `plugins/intrix`, upload it under Customize > Plugins > Add > Upload plugin, then connect Intrix in the plugin's Connectors tab. Skills load on all three surfaces. The fixed-URL remote MCP loads in Code; Cowork and claude.ai require connecting it in that tab. A CLI install stays on that machine and does not sync to your account.

외부 과제는 인용 출처에 맞는 채널과 형식을 권하면 고객이 고르고, Claude가 초안을 만듭니다. 고객이 회사 계정으로 직접 게시한 뒤 게시 주소로 report_done을 호출합니다. 일반 이용자를 가장한 후기·답변·댓글이나 여러 계정용 글은 작성하지 않습니다. 광고·협찬 표기가 필요하면 안내하며, 언론 게재 여부는 편집부가 결정합니다.

For external tasks, Claude recommends a channel and format matching cited sources. The customer chooses, Claude drafts, and the customer publishes through the company account. Completion is reported with the published URL using report_done. Drafts never pose as ordinary users or supply posts for multiple accounts. Claude explains any required advertising or sponsorship disclosures. Editors decide whether to publish contributed articles or press releases.

外部の課題では、Claudeが引用元に合うチャネルと形式を提案し、お客様が選んだ後に下書きを作成します。お客様が会社のアカウントで直接公開し、公開URLを使ってreport_doneで完了を報告します。一般利用者を装う口コミ・回答・コメントや複数アカウント用の投稿は作成しません。広告・協賛に必要な表示をご案内し、寄稿文やプレスリリースの掲載可否は編集部が決定します。
