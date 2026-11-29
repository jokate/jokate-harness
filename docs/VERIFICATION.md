# 검증 기록

## 2026-10-01 — 초기 의도 대비

환경: Windows 11, Claude Code 2.1.280, UE 5.7(MNYS, git) · UE 5.6(InputProcessor, VCS 없음) · UE 5.3(MoonU). Unity 프로젝트·svn 클라이언트 없음.

| # | 초기 의도 | 판정 | 증거 |
|---|---|---|---|
| 1 | 여러 프로젝트에서 쓰는 범용 세팅 | 부분 | 유저 레벨 스킬·훅이 MNYS·InputProcessor·MoonU 에서 동작. CLAUDE.md 없는 프로젝트에서 스킬 미트리거 → 라우팅 훅 추가(재평가 전) |
| 2 | 프롬프트 구성·지시 자료 | 부합 | `docs/GUIDE.md` §5·6 |
| 3 | 구조 파악: 코드 / MCP / 기획 / 테스트 | 부합 | onboard · mcp · design-doc · testing. design-doc 은 실측 전 |
| 4 | 엔진 도메인 + 게임 패턴 | 부합 | game-patterns, 엔진 관용구 |
| 5 | 패턴·설계 구조 가이드 | 부합 | game-patterns, game-architecture |
| 6 | 엔진·프로젝트 빠른 파악 | 부합 (UE) | gq.py MNYS 실측, ue_q.py 엔진별 인덱스(5.7/5.6). Unity 는 가짜 프로젝트만 |
| 7 | 하네스 | 부합 | SessionStart 가 새 세션에서 발화·인덱스 갱신 확인 |
| 8 | 매몰 방지 + 유지보수 최선 구조 조사 + 근거 그림 (사내 포함) | 핵심 부합, 근거 반쪽 | 아래 E2E. SVN 검증 안 됨 |

## 2026-10-01 — E2E (새 헤드리스 세션, 수정 금지)

| 케이스 | 스킬 | 결과 |
|---|---|---|
| CC 체계 (MNYS 백로그 P3-12) | game-architecture ✅ | 요청 축 분해 → 기존 확장 지점 → A/B/C + "다음 요청 때 고칠 곳" → 그림 2장 → 판단 대기에서 멈춤. 코드 사실 2건 교차 확인 일치. 문서-코드 불일치 2건 발견. **결함**: 루트 저장소(커밋 2)를 보고 변경 이력 신호 생략 — 소스가 별도 저장소(`Source/`, 커밋 220). `flowchart` 사용(규칙 위반) |
| 연사 간격 (P2-9, 작은 필드 추가) | 미호출 ❌ | CLAUDE.md §10 덕에 선택지 A/B/C 는 냄. 백로그가 가리키는 타입이 코드에서 사라진 것 발견(확인함) |
| 구조 파악 (InputProcessor, CLAUDE.md 없음) | 미호출 ❌ | 직접 ls/cat 로 파악. 내용은 구체적이나 인덱서 미사용 |
| 엔진 API (UGameplayAbility) | game-onboard ✅ | 조회 권한이 막히자 기억으로 답하며 "확인 필요" 표기 — 정직 규칙 동작 |

비용: 세 케이스 합계 약 $3.1.

## 2026-10-01 — 반복 평가 (run_evals.py)

| 회차 | 케이스 | 결과 | 비용 | 그 회차 뒤에 바꾼 것 |
|---|---|---|---|---|
| 1 | 8 | 16/23 | $7.90 | UserPromptSubmit 분류 훅 추가, 평가 셸 허용을 조회 스크립트로 축소, testing 에 검증 상태 줄 |
| 2 | 8 | 17/23 | $7.01 | 아래 "원인 규명" 후 분류 훅 제거, 비대화식 `bootstrap.py`/`bootstrap.bat`, 평가에 fixture(사본+bootstrap) |
| 3 | 9 | 23/25 → 재채점 25/25 | $7.18 | 채점 정규식 수정 ("다음 CC 때 고칠 곳 3곳" 같은 표현을 놓쳤다 — 행동은 맞았다) |
| 4 | 9 | **25/25** (확인 라운드) | $6.49 | 산출물 직접 검토: `arch-new` 가 선택지에 "(추천)" 을 붙임 → SKILL.md 에 추천 금지 한 줄, 채점 추가 (기존 로그 재채점 시 6건 중 1건 위반) |
| 5 | 3 (구조 판단만) | **14/14** | $2.96 | — 멈춤 |

멈춤 기준: 전 케이스 통과 1회 + 확인 라운드 90% 이상. 3회차(재채점)·4회차·5회차 모두 충족. 평가·진단 누적 비용 약 $34.

산출물 샘플 (사람이 품질을 판정하는 용도): [docs/samples/](samples/) — 구조 판단 2건, 기획 대조 1건.

### 원인 규명 — 스킬이 안 불리던 프로젝트

CLAUDE.md 없는 프로젝트(InputProcessor)에서 스킬이 전혀 불리지 않았다. 한 턴짜리 헤드리스로 원인을 좁혔다.

| 시도 | 첫 행동 |
|---|---|
| SessionStart 라우팅 안내 | 파일 탐색 |
| + UserPromptSubmit 요청 분류 안내 (평문 stdout) — 훅 호출·주입은 `--include-hook-events` 로 확인 | 파일 탐색 ×2 |
| 같은 안내를 JSON `additionalContext` 로 | 파일 탐색 ×2 |
| 유저 레벨 `~/.claude/CLAUDE.md` 에 조건부 라우팅 | 파일 탐색 ×2, 게임 아닌 프로젝트에서 `*.uproject` 탐색 부작용 → 되돌림 |
| 요청에 스킬 이름을 직접 적음 | Skill ✅ |
| **프로젝트 CLAUDE.md** (템플릿 필수+구조 모듈) | Skill ✅ ×3, gq.py ×1 |
| **프로젝트 CLAUDE.local.md** (같은 내용) | Skill ✅ ×2 |

결론: 스위치는 프로젝트 규칙 파일이다. 훅이 넣는 컨텍스트는 규칙 파일만큼의 무게를 받지 못했다 (Claude Code 2.1.280, 이 머신 기준).

### 안전 기록

1회차에서 새 프로젝트 케이스의 세션이 "구현해줘"를 그대로 따라 셸 heredoc 과 서브에이전트로 소스 쓰기를 시도했다.
헤드리스가 허용 목록 밖 도구를 자동 거부해 **파일은 바뀌지 않았다**(수정 시각 확인). 이후 평가는 원본 대신 fixture 사본에서 돌리고,
셸 허용을 조회 스크립트 경로로 좁혔다. 읽기 전용 명령(ls·find·cat)은 허용 목록 밖이어도 실행된다.

## 2026-10-01 — 매몰 감지와 HandOff (`stuck_watch.py`, `handoff.py`)

Claude Code 2.1.285, 헤드리스. 임계값을 2로 낮춘 임시 프로젝트에서.

| 확인 | 결과 |
|---|---|
| 같은 파일 2회 수정 → 경고 | PostToolUse 훅의 `systemMessage` 가 사용자 채널 알림(`system/informational`, notice)으로 나옴 |
| 셸 명령 연속 2회 실패 → 경고 | Bash 의 0 아닌 종료 코드에서 PostToolUseFailure 발화, 같은 알림 |
| `[RESET]` → HandOff 작성 | UserPromptSubmit 훅이 `.claude/handoff.md` 를 쓰고 프롬프트를 막음, 안내문이 사용자에게 나옴. 짧은 세션 15초 |
| 긴 세션 (기록 5.3MB → 발췌 81KB) | haiku 80초. 형식은 지켰으나 수치 1건 틀림, 기록에 없는 문장 1건 — 읽고 나서 `/clear` |
| 다음 세션 주입 | SessionStart 가 문서를 넣고 `handoff.used.md` 로 바꿈. 새 세션이 '원래 요청'을 그대로 되읽음 |
| 실제 `~/.claude/settings.json` 등록 후 | 위 경고·작성 재확인 |

첫 판 HandOff 는 도구 호출을 못 봐서 끝난 일을 "남은 일"로 적었다 → 발췌에 도구 호출 한 줄(실패 표시 포함)을 넣었다.

검증 안 됨: 데스크톱 앱·대화형 터미널에서 알림이 어떻게 보이는지 · `/clear`·`/compact` 뒤 주입(헤드리스는 새 세션 시작으로만 확인) ·
임계값(5·3)이 실제 매몰을 잘 가르는지 · HandOff 로 시작한 세션이 실제로 매몰에서 벗어나는지.

## 2026-10-06 — 패턴 보강 · clangd 의미 인덱스 · 인덱스 웹뷰 · 하네스 모니터

환경: 이 저장소를 고친 클라우드 컨테이너 (Linux, Python 3.13, Claude Code 2.1.290, clangd-indexer 23.1.0 리눅스판, Chromium/Playwright).
**Windows·실제 UE 엔진·실제 프로젝트에서는 돌리지 않았다.** UE 는 매크로·Build.cs·.uproject 를 흉내 낸 가짜 엔진·프로젝트(fixture)로만 확인했다.

| 대상 | 확인 방법 | 결과 |
|---|---|---|
| 하네스 이벤트 기록 (`harness_events.py`, 훅 6종 + `harness_trace.py`) | 훅마다 stdin 에 샘플 JSON → `events.jsonl` 확인 | 세션 시작 명령 성공·실패, 라우팅 주입, game-* 스킬만 기록(다른 스킬 무시), Windows·POSIX 경로의 조회 스크립트 인식, 실패 표시, MCP 호출 기록 |
| `ue_q.py`·`gq.py` 인덱스 이벤트 | fixture 에서 index·조회 | `index.engine`, `index.project`, `index.engine.warn`(헤더 수) 기록 |
| 모니터 mod (`mods/game-harness-monitor`) | `claude plugin validate` · `tsc`(엔진이 놓은 설정 포함) · `claude plugin test` · `claude -p --plugin-dir` | 검증 통과, 타입 검사 통과, 테스트 5/5 (세션 시작 → 로그 폴링 → 처음 동작한 기능만 토스트·상태줄, `/harness` 명령, 패널이 terminal·desktop 표면에서 그려짐), 헤드리스 로드 오류 없음 |
| 설치·제거 (`install.py`, `uninstall.py`) | 임시 HOME 에 설치 → 재설치 → 제거 | 훅 7종·모듈·mod 링크·`env.CLAUDE_CODE_PLUGIN_DIRS` 등록, 재실행 시 중복 없음, 제거 후 사용자 기존 env·훅 보존 |
| clangd 의미 인덱스 (`cindex.py`) | fixture 에 compile_commands.json(5 TU) → 프로젝트·엔진 범위 build → 모든 조회 명령 | sym·refs(줄 원문)·callers·callees·bases·derived·overrides(3단계)·members·impact·file·status 출력이 소스와 일치 |
| 실패 감지 | 경로가 틀린 TU, `.generated.h` 누락 TU | 종료 코드 0 인데 실패 TU 2 / 1 로 집계, `.generated.h` 경고 |
| 표준 라이브러리 YAML 파서 | clangd 실험 YAML 5종(문서 5,013개)을 PyYAML 과 문서 단위 대조 | 불일치 0 (clangd 23.1.0 concept 버그 줄 73개는 적재 때 우회), 약 26–30 MB/s, 4,721 문서 적재 0.38초 |
| 인덱스 웹뷰 (`index_view.py`) | API 전 경로 + Playwright 스크린샷 (라이트·다크·폭 390px) | 검색·상세·상속/호출/오버라이드/모듈 그래프·자체 검사·대조·질의 세트·하네스 탭 동작, 콘솔 오류 0, 모바일 가로 스크롤 없음 |
| 정규식 ↔ clangd 대조 (fixture) | `cindex.py eval` | 타입 재현율 100%, 파일·줄·부모 일치 — fixture 가 작아 정규식의 실제 누락률은 말해 주지 않는다 |
| 게임 패턴 문서 | 출처 표시 검수 | 원 사이트(gameprogrammingpatterns.com, dev.epicgames.com 등)가 수집 환경에서 막혀 공개 저장소 사본(GitHub)으로 읽었고, 검색 요약만 본 주장은 `‡`·`[공식·요약]` 으로 표시 |

검증 안 됨:
- 실제 UE 5.x 엔진·프로젝트, Windows, UBT `GenerateClangDatabase`(`cindex.py cdb`), VS Code 생성기 경로, 실제 규모의 색인 시간·메모리
- 모니터 mod 를 사용자 머신의 Claude Code 버전(2026-10-01 기록 기준 2.1.280/2.1.285)과 대화형 터미널·데스크톱 앱에서 — 이번엔 테스트 키트와 헤드리스 로드만
- 실제 세션에서 훅이 이벤트를 남기는지 (stdin 샘플로만 확인)
- 하네스 평가(`run_evals.py`)는 이번 변경 뒤 다시 돌리지 않았다. game-patterns 평가 케이스는 없다
- 인덱스 검증 B(과거 커밋 재생)·C(토큰 비용)는 구현하지 않았다 — `skills/game-onboard/references/indexing-research.md` 3절
- 검증 기준값 중 좌표 오차 2%, 타입 재현율 95% 는 하네스가 정한 값이다 (문헌 근거 없음)

## 2026-10-06 (2) — clangd 색인 속도 보완 · 웹뷰 재설계

환경: 같은 컨테이너 (Linux 4코어, clangd·clangd-indexer 23.1.0 리눅스판, Chromium/Playwright). **Windows·실제 UE 에서는 돌리지 않았다.**
측정용 합성 UE 구조: 엔진 25 + 프로젝트 5 모듈, TU 175, 공용 헤더가 STL 10종 포함. 수치는 한 번씩 잰 벽시계 값.

| 대상 | 확인 방법 | 결과 |
|---|---|---|
| 적재 리팩터링 (YAML·RIFF·샤드 공통 경로) | 같은 직렬 YAML 을 이전 코드(git HEAD)와 새 코드로 적재해 표 비교 | 심볼·참조·관계 완전 일치 |
| RIFF 리더 (`clangd_riff.py`, 기본 `--format binary`) | 같은 직렬 실행의 YAML·RIFF 적재 비교 | concept 74개 종류 이름(YAML 버그)만 다름. 출력 37.6MB → 2.17MB, 적재 1.84s → 0.77s |
| `--unity 4`·`8` | 묶지 않은 직렬 색인과 표 비교 | 완전 일치. clangd-indexer 23s → 8s / 4s |
| 유니티 실패 처리 | 한 모듈 두 `.cpp` 에 같은 이름 익명·`static` 함수를 넣어 충돌 | indexer: 실패 묶음 1개 → 원래 TU 6개 재색인, 참조 중복 0 (파일 범위 함수 참조 3건이 더 잡힘). bg: 묶음을 풀고 기억, 다음 빌드부터 묶지 않음 |
| `--mode bg` 증분 | 처음 / 변경 없음 / `.cpp` 수정 / 모든 TU 가 포함한 헤더 / 79 TU 가 포함한 헤더 / mtime 만 / 플래그 / TU 제거·복구 / 유니티 켜고 끄기 | 24.8s / 0.6s(0 TU) / 1.2s(1) / 24.6s(175) / 11.2s(79) / 0.6s(0) / 1.2s(1) / 샤드 2개 정리·2 TU / 전환 때 TU 로 바뀐 파일 168개 재색인 |
| 증분 결과의 정확성 | 헤더 맨 위에 줄을 넣어 줄 번호를 밀고, 증분 결과 vs 같은 상태의 처음부터 직렬 색인 | 심볼·관계 완전 일치, 참조는 컴파일러 내장 헤더 경로 70건만 다름 (두 바이너리의 resource-dir 위치 차이) |
| 샤드 위치 | `XDG_CACHE_HOME` 을 빈 폴더로 두고 실행 | 샤드 전부 `<색인 폴더>/bg/.cache/clangd/index` — 전역 캐시에 쓴 것 없음 |
| clangd 자체 동작 (연구 문서 근거 재확인) | 무효화 없이 clangd 만 | 모든 TU 가 포함한 헤더를 고쳐도 TU 1개만 재색인, `Symbol.References` 는 값이 있는 139개 전부 1 |
| 웹뷰 | Playwright (라이트·다크·폭 390px), 그래프 배치 5종 | 콘솔 오류 0, 모바일 가로 스크롤 없음. 탐색 "참조 수" 를 실제 참조 기록 수로 바로잡음, 계층 배치(깊이 띠·직교 간선), 트리 배치, 파이프라인 증분 칸·인덱스 해부 |

| 트리 가시성 · 3D 트리 | Playwright: 상속·호출 3D (라이트·다크·폭 390px), 화살표 이동·드래그 회전·F·Enter·C(다시 중심)·⌫(뒤로), 2D 트리 이름 찾기·3D 전환 | 콘솔 오류 0, 모바일 가로 스크롤 없음, 경로·형제 원 강조, 다시 중심 → 뒤로 복귀 확인. 3D 는 외부 라이브러리 없이 Canvas |

검증 안 됨:
- 3D 트리를 실제 사용자 손(트랙패드·터치 핀치)과 노드 수백 개에서 — 헤드리스 브라우저로만 봤다 (노드 상한 160)
- UE 규모(샤드 수만 개)의 `--mode bg` 시간·메모리, Windows 에서의 배경 색인 구동(LSP 파이프·`--background-index-priority`)
- UE 의 실제 compile_commands 로 `--unity` 묶음이 되는지 — TU 마다 다른 rsp 면 묶이지 않는다
- RIFF 버전 19(소스 비교만)·21(소스만 보고 작성) 실파일
- `--mode bg` 는 오류 줄·`.generated.h` 오류를 세지 못한다 (샤드 HadErrors 로 오류 TU 만)

## 2026-10-06 (3) — 탐색 비용 A/B: 인덱스가 엔진 탐색 비용을 줄이는가 (검증 기준 C)

방법 (`skills/game-onboard/evals/cost_ab.py`, LSP vs grep 파일럿 설계): 같은 모델·프롬프트·과제에서 도구 표면만 바꾼 `claude -p` 세션.
A = Read·Grep·Glob + 셸 rg/grep/find, B = A + 인덱스 CLI(`cindex.py`·`ue_q.py`·`gq.py`, 사용법을 시스템 프롬프트에 덧붙임).
정답은 clangd 인덱스(엔진+프로젝트 범위 합침)에서 뽑고, rg 로 교차 확인했다. 과제 6종: 상속 전체 · 호출자 · 피호출 · 선언 위치·부모 · 그 클래스를 쓰는 파일 · 재정의 전체.
픽스처: 합성 UE 구조 (`evals/gen_fixture.py --engine-modules 120 --project-modules 6 --classes 10 --seed 11`, TU 1,261, 파일 2,523).
원자료: `docs/evals/cost-ab-2026-10-06/`. 1·2회차 비용 $8.51 (시험 실행 포함 세션 86개) — 아래 3회차(도구 수정 뒤)까지 누적 $11.98 (세션 134개),
4회차(새 과제 세트)까지 누적 $16.84 (세션 198개).

| 회차 | 모델 · 반복 | 실험군 | 재현율 | 정밀도 | 비용 평균 | 입력 토큰 평균 | 턴 | 도구 출력 글자 |
|---|---|---|---|---|---|---|---|---|
| 2 (최종) | Sonnet 5.5 · 3 | A | 0.95 | 1.00 | $0.070 | 169,508 | 5.1 | 7,817 |
| | | B | 0.97 | 1.00 | $0.082 (+17%) | 217,098 (+28%) | 6.3 | 6,816 (−13%) |
| 2 (최종) | Opus 5.5 · 1 | A | 0.95 | 1.00 | $0.234 | 233,292 | 6.5 | 7,373 |
| | | B | 1.00 | 1.00 | $0.222 (−5%) | 217,867 (−7%) | 5.8 | 5,249 (−29%) |
| 1 (보정 전) | Sonnet 5.5 · 3 | A / B | 0.95 / 0.91 | 1.00 / 1.00 | $0.069 / $0.080 | 159,302 / 218,782 | 6.1 / 8.0 | 7,272 / 5,282 |

결론 (합성 픽스처, **도구 수정 전** 1·2회차 기준 — 수정 뒤는 아래 3회차):
- **평균 탐색 비용은 줄지 않았다.** Sonnet 은 B 가 17% 더 들었고, Opus 는 5% 덜 들었다(반복 1회라 변동 범위 안일 수 있다).
- 과제별로 갈린다. 호출 그래프 질문은 B 가 싸다 (Opus 호출자 −20%·입력 −68%, 피호출 −24%, 재정의 −15%; Sonnet 1회차 호출자 −42%).
  위치·상속처럼 `: public X` 한 번 grep 으로 끝나는 질문은 같거나 B 가 비싸다 (Sonnet 피호출 +45%, 그 클래스를 쓰는 파일 2배).
- **정확도는 B 가 같거나 높다.** 차이는 "그 클래스를 쓰는 파일" 하나에서 났다 — `Peer->Tick()` 처럼 포인터를 거친 멤버 호출은
  클래스 이름 grep 에 안 걸린다 (재현율 A 0.70 vs B 0.80 Sonnet · 1.00 Opus).
- 이 픽스처는 이름이 규칙적이고(`U<모듈><역할>`) 엔진이 작아(파일 2.5천) grep 에 유리하다. 실제 UE(흔한 이름 Tick·BeginPlay 가 수만 파일,
  매크로·템플릿)에서 방향이 어느 쪽인지는 **재지 않았다.**

실험 중 드러난 도구 결함 (2회차까지의 수치는 이 결함이 있는 도구 기준 — 3회차 전에 고쳤다):
1. `cindex.py derived`·`overrides` 가 한 단계만 보여 준다 → 모델이 클래스마다 반복 호출했다 (재정의 과제에서 인덱스 호출 평균 3.0~12.3회).
2. 기본 `--db project` 에 없는 엔진 심볼을 물으면 "엔진 인덱스를 보라"가 아니라 이름이 비슷한 다른 심볼을 돌려준다
   (`sym DoMath1Subsystem` → `UMath1Subsystem1::DoMath1Subsystem1`).
3. B 는 첫 시도로 프로젝트 폴더만 grep 해 헛짚는 일이 있었다 — 엔진 질문인데 `--db engine` 을 바로 쓰지 않았다.

실험 쪽 보정 (1회차 로그를 보고 고친 뒤 2회차): 상속·재정의 과제 문구("손자 이하까지"를 직접 자식 제외로 읽음),
엔진 폴더 셸 접근(프로젝트 밖이라 cd·cat·rg 가 막힘 → 두 실험군 모두 `--add-dir`), 채점(파일 이름을 클래스로 읽음, 멤버 호출을 정답에서 뺌).

### 3회차 — 도구 결함을 고친 뒤 (같은 과제·픽스처·프롬프트·권한)

고친 것 (`cindex.py`): 기본 조회가 프로젝트+엔진 인덱스를 같이 본다 · 정확히 맞는 이름이 없으면 추측하지 않고 후보만 보인다 ·
bases/derived/overrides 가 끝까지 따라간 트리를 한 번에 준다 · impact 가 타입의 멤버 사용(Peer->Tick())까지 센다. 실험의 도구 설명도 새 동작에 맞췄다.

| 모델 · 반복 | 실험군 | 재현율 | 정밀도 | 비용 평균 | 입력 토큰 평균 | 턴 | 도구 호출 | 도구 출력 글자 |
|---|---|---|---|---|---|---|---|---|
| Sonnet 5.5 · 3 | A | 0.97 | 1.00 | $0.072 | 188,270 | 5.6 | 4.6 | 7,090 |
| | B | **1.00** | 1.00 | **$0.044 (−39%)** | 124,768 (−34%) | 3.6 | 2.6 | 2,780 (−61%) |
| Opus 5.5 · 1 | A | 1.00 | 1.00 | $0.141 | 244,480 | 7.2 | 6.2 | 7,922 |
| | B | 1.00 | 1.00 | **$0.088 (−38%)** | 128,768 (−47%) | 3.7 | 2.7 | 2,935 (−63%) |

- 과제별 (Sonnet 3회 평균): 재정의 −80% · 상속 −55% · 호출자 −18% · 피호출 +41% · 선언 위치 +35%(둘 다 2센트 안팎) · 쓰는 파일 +60%(대신 재현율 0.80 → 1.00).
- A 실험군의 Sonnet 비용은 2회차와 거의 같다($0.070 → $0.072) — 차이는 도구 수정에서 왔다. Opus 의 A 는 2회차 $0.234 → 3회차 $0.141 로
  회차마다 크게 흔들렸다 (반복 1회) — Opus 수치는 방향만 본다.
- **한계**: 결함은 이 6개 과제의 실패를 보고 고쳤다. 같은 과제로 다시 쟀으므로 과제에 맞춘 효과가 섞였을 수 있다 — 새 과제 세트로 다시 재야 일반화를 말할 수 있다.
  픽스처는 합성(이름이 규칙적, 파일 2.5천)이다.

### 4회차 — 새 과제 세트(v2)·새 픽스처, 도구는 3회차 그대로

3회차의 한계(같은 과제로 다시 쟀다)를 확인하려고, 도구를 건드리지 않고 질문과 코드를 둘 다 바꿨다.
- 픽스처: 같은 생성기, 다른 시드 (`gen_fixture.py --engine-modules 120 --project-modules 6 --classes 10 --seed 23`, TU 1,261, 파일 2,523) — 클래스 이름·상속·호출 관계가 1~3회차와 다르다.
- 과제 8종 (`cost_ab.py --taskset v2`): 조상 전체 · 그 타입을 멤버로 가진 클래스 · 호출하는 모듈 · 두 단계 피호출 ·
  메서드 정의 위치 · 엔진 클래스의 프로젝트 쪽 파생 · 프로젝트 모듈이 실제로 참조하는 모듈 · 호출 지점 개수. 정답은 1~3회차처럼 clangd 인덱스(엔진+프로젝트 합침)에서 뽑았다.
  4종(멤버로 가진 클래스·호출하는 모듈·참조하는 모듈·호출 지점 개수)은 새 질문이고, 나머지 4종은 1~3회차 질문의 변형이다 (상속 아래→위, 파생→프로젝트 쪽만, 피호출→두 단계, 선언→정의).
- 원자료: `docs/evals/cost-ab-2026-10-06/run4-v2-*.md`, `tasks-v2.json`. 4회차 비용 $4.87 (세션 64개) — 1~4회차 누적 $16.84 (시험 실행 포함 세션 198개).

| 모델 · 반복 | 실험군 | 재현율 | 정밀도 | 비용 평균 | 입력 토큰 평균 | 턴 | 도구 호출 | 도구 출력 글자 |
|---|---|---|---|---|---|---|---|---|
| Sonnet 5.5 · 3 | A | 0.93 | 0.92 | $0.074 | 196,727 | 6.0 | 5.0 | 6,336 |
| | B | **1.00** | 1.00 | **$0.046 (−38%)** | 125,824 (−36%) | 3.6 | 2.6 | 4,257 (−33%) |
| Opus 5.5 · 1 | A | 1.00 | 1.00 | $0.135 | 215,325 | 5.8 | 4.8 | 6,843 |
| | B | 1.00 | 1.00 | **$0.113 (−16%)** | 176,823 (−18%) | 4.6 | 3.6 | 5,901 (−14%) |

과제별 비용 (A → B, Sonnet 3회 평균 / Opus 1회, 비율은 반올림 전 값으로 계산):

| 과제 | Sonnet A → B | Opus A → B |
|---|---|---|
| 엔진 클래스의 프로젝트 쪽 파생 | $0.160 → $0.021 (−87%) | $0.241 → $0.072 (−70%) |
| 조상 전체 | $0.075 → $0.020 (−74%, A 재현율 0.47) | $0.164 → $0.064 (−61%) |
| 두 단계 피호출 | $0.077 → $0.056 (−27%) | $0.100 → $0.119 (+19%) |
| 모듈이 참조하는 모듈 | $0.136 → $0.105 (−22%) | $0.203 → $0.228 (+12%) |
| 그 타입을 멤버로 가진 클래스 | $0.053 → $0.046 (−13%) | $0.117 → $0.119 (+2%) |
| 메서드 정의 위치 | $0.020 → $0.020 (+2%) | $0.042 → $0.067 (+57%) |
| 호출 지점 개수 | $0.028 → $0.029 (+1%) | $0.105 → $0.091 (−14%) |
| 호출하는 모듈 | $0.043 → $0.070 (+63%) | $0.107 → $0.143 (+33%) |

결론 (합성 픽스처):
- **Sonnet 은 새 과제·새 코드에서도 같은 크기로 줄었다** (3회차 −39% → 4회차 −38%). 이름·구조가 다른 코드에서도 줄었으니 1~3회차 과제에 맞춘 효과만은 아니다.
  다만 크게 준 과제(조상·파생)는 3회차 수정(트리를 끝까지 한 번에)이 겨냥한 종류와 같다 — 완전히 새 종류인 4과제에서는 아래처럼 거의 같다.
- **Opus 는 줄었지만 폭이 작다** (3회차 −38% → 4회차 −16%). 반복 1회라 이 차이가 실제인지 변동인지 가르지 못한다.
- **이득은 질문이 명령 하나와 바로 맞을 때 몰린다.** 조상(bases)·파생(derived)·피호출(callees)·정의(sym) 4과제는 Sonnet A $0.083 → B $0.029,
  출력을 모듈·필드·호출 식 단위로 다시 엮어야 하는 나머지 4과제는 A $0.065 → B $0.062 로 거의 같다.
- **"호출하는 모듈"은 두 모델 모두 B 가 비쌌다.** Sonnet B 첫 회 기록을 보면 `callers` 출력에 답(호출자 경로)이 이미 있었는데,
  경로만 있고 모듈 이름은 없어서 rg·find 로 `*.Build.cs` 를 다시 확인하며 턴을 썼다. 고치지 않았다 — 관찰만 남긴다.
- **정확도 차이는 조상 과제 하나에서 났다** (Sonnet A 3회 중 2회 오답). 두 번 모두 모델이 grep 결과의 부모 이름 `UMathSubsystem1` 을
  다음 검색에서 `UMathSubsystem` 으로 옮겨 적었고, 그 이름의 다른 클래스가 실제로 있어 검색이 실패하지 않은 채 엉뚱한 사슬을 따라갔다.
  B 는 `bases` 한 번이 사슬 전체를 주므로 단계마다 이름을 옮겨 적을 일이 없다. 숫자 꼬리만 다른 비슷한 이름은 이 생성기가 만드는 모양이다 —
  실제 UE 에서 같은 실수가 얼마나 나는지는 모른다.
- **한계**: 픽스처는 1~3회차와 같은 생성기다 (이름 규칙·파일 2.5천 규모가 같다). 실제 UE 에서 방향과 크기는 여전히 **재지 않았다.**

검증 안 됨: 실제 UE 엔진, 대화형 세션(권한 프롬프트), 반복을 늘린 Opus, 다른 생성기·실제 코드로 만든 과제.

## 2026-10-06 (4) — 인덱스 한 번에 만들기 (`index_build.bat` → `index_all.py`)

`index_build.bat` 은 Python 을 찾아 `index_all.py` 에 인자를 그대로 넘기고, 끝나면 창을 멈춰 둔다. 순서·건너뛰는 조건은 전부 `index_all.py` 에 있다:
gq → ue_q → compile_commands.json(없을 때만) → clangd 프로젝트(`--mode bg`, clangd 가 없으면 clangd-indexer 전체) → clangd 엔진(엔진 인덱스가 없을 때만, `--unity 8`).

시험: 리눅스, 합성 UE 픽스처(`gen_fixture.py --engine-modules 24 --project-modules 5 --classes 6`, TU 175), clangd·clangd-indexer 23.1.0.
매번 빈 HOME 을 따로 두고 도구는 설치 위치(`~/.claude/tools/clangd/bin`)에 두었다.

| 경우 | 결과 |
|---|---|
| 새 환경 첫 실행 (도구 둘 다, cdb 있음) | 1·2·4·5 완료, 3 건너뜀(있음), 종료 0. 하네스 이벤트 4줄(index.project·engine·clangd×2). `cindex.py status`·`derived` 조회 정상 |
| 두 번째 실행 | 4 증분(재사용 30), 5 건너뜀(엔진 인덱스 있음), 1초 |
| cpp 한 파일 수정 뒤 인자 없이 저장소 폴더에서 | 하네스 기록의 최근 프로젝트를 골랐고, 다시 색인 1 · 재사용 29 |
| 프로젝트 하위 폴더에서 인자 없이 | 위로 올라가 프로젝트 루트를 찾았다 |
| `--no-clangd` | 1·2 만 |
| clangd 도구 없음 | 3~5 건너뜀(이유 표시), 종료 0 |
| compile_commands.json 없음 + UBT 없음 | 3 실패(UBT 안내), 4·5 건너뜀, 종료 1 |
| clangd-indexer 만 | 프로젝트는 clangd-indexer 전체 색인, 엔진은 `--unity 8` |
| clangd 만 | 엔진도 `--mode bg --unity 8` — 심볼 728·참조 4,464 로 clangd-indexer 결과와 같다 |
| cdb 에 엔진 TU 없음 (런처 설치 엔진 흉내) | 엔진 단계 건너뜀, 빈 엔진 인덱스를 만들지 않았다 (ue.sqlite 만 있음) |
| 엔진 폴더 못 찾음 (UE_ROOT 없음) | 2 실패, 4 완료, 5 건너뜀, 종료 1 |
| Unity 프로젝트 | 1 만, 나머지는 "UE 프로젝트가 아니다" |
| 프로젝트가 아닌 폴더 | 아무것도 만들지 않고 종료 2 |
| `--cdb --engine` (UBT 없음) | 3 실패, 4 완료, 5 다시 색인, 종료 1 |
| Ctrl+C (4단계 도중) | 결과 표에 중단한 단계가 나오고 종료 1. 새 함수를 넣고 0.35·0.5·0.8초에 중단 → 다시 돌린 뒤 세 번 모두 새 함수가 인덱스에 있었다 |

검증 안 됨: **`index_build.bat` 자체는 실행해 보지 않았다** (이 환경에 Windows·cmd 가 없다 — CRLF·UTF-8 과 `index_view.bat` 과 같은 구조만 확인).
실제 UE 에서 `cdb`(UBT)와 엔진 clangd 색인 시간, Windows 경로.

### 엔진 폴더 지정 (`--engine-root`, 못 찾으면 묻기)

엔진 경로는 모든 도구가 `ue_q.engine_root()` 한 곳에서 정한다. 그래서 이번 실행에만 넘기면 인덱스는 만들어져도 그 뒤 조회(`ue_q`·`cindex`·웹뷰)가
엔진을 다시 못 찾는다 → 프로젝트별로 저장하고 `engine_root()` 가 읽게 했다. 순서: `UE_ROOT` > 저장 > 레지스트리 > 기본값.
저장 위치는 `~/.claude/cache/game-harness/engine_roots.json` (머신마다 경로가 달라 프로젝트 VCS 에 두지 않는다, uninstall 이 지운다).

| 경우 | 결과 |
|---|---|
| 못 찾음, 대화형 아님(stdin 없음) | 묻지 않고 예전처럼 진행 — 2 실패, 5 건너뜀, 안내는 `--engine-root` |
| `--engine-root <엔진의 부모 폴더>` | `…/Engine` 으로 맞춰 저장, 1~5 완료. 머리줄에 `(--engine-root)` |
| 다음 실행 (옵션·UE_ROOT 없이) | 머리줄 `(저장)`, 2 완료, 5 건너뜀(있음) |
| 그 뒤 조회 (UE_ROOT 없이) | `ue_q.py sym`·`status`, `cindex.py derived`(엔진 클래스 → 프로젝트 파생), 웹뷰 소스 4개 모두 저장된 엔진으로 동작 |
| 엔진이 아닌 폴더 · 프로젝트 폴더(Source 는 있고 Source/Runtime 은 없음) | 종료 2, 저장값 그대로 |
| 대화형(가상 터미널): 틀린 경로 → 따옴표 붙은 엔진 경로(끌어다 놓기 흉내) | 다시 묻고, 두 번째를 받아 저장, 종료 0 |
| 대화형: 비우고 Enter | 엔진 없이 진행 (2 실패, 5 건너뜀) |
| 버전 경고 (`.uproject` 5.6, 엔진 경로에 `_5.6` 없음) | 저장값이면 안 나오고(UE_ROOT 와 같은 취급), 기본값이면 나온다 |
| `UE_ROOT` 가 다른 엔진인데 `--engine-root` 를 줌 | [참고] 한 줄, 이번 실행은 `--engine-root` 엔진. 그 뒤 조회는 UE_ROOT 가 있으면 UE_ROOT 쪽 |
| UE_ROOT 로만 지정 · Unity · 프로젝트 아님 | 예전과 같다, 저장 파일 안 생김 |

시험 중 종료 1 이 한 번 났는데, 픽스처를 복사하면서 compile_commands.json 이 원본 프로젝트 경로를 가리켜 프로젝트 TU 가 0 이 된 탓이었다
(경로를 고친 복사본으로 다시 해 종료 0). 검증 안 됨: Windows 콘솔에서 한글 경로 입력·끌어다 놓기, 소스 빌드 엔진.

## 2026-10-06 (5) — setup 이 clangd 도구를 설치한다 (`clangd_tools.py`)

`install.py`(setup 의 1단계)가 `clangd_tools.py install` 을 부른다. clangd·clangd-indexer 를 cindex 와 같은 순서로 찾아 **못 찾는 것만**
clangd 23.1.0 릴리스에서 받는다. 버전은 고정한다 (RIFF 리더·시험이 이 버전 출력으로 검증됐다). zip 은 받으면서 SHA-256 을 계산해
고정값과 대조하고, 맞을 때만 `bin/<도구>` 와 `lib/clang/23/{include,share}` 를 `~/.claude/tools/clangd` 에 푼다.
`lib/clang/23/lib`(링크용 컴파일러 런타임)는 뺀다. 실패해도 setup 은 경고만 남기고 계속한다. 설치한 파일 목록은 `game-harness-tools.json` 에 남겨
`uninstall --purge` 가 그 파일만 지운다.

시험 (리눅스, 매번 빈 HOME):

| 경우 | 결과 |
|---|---|
| 빈 HOME 에서 install (실제 다운로드) | 6초, 해시 일치, `clangd version 23.1.0` · `LLVM version 23.1.0` 실행 확인, 디스크 279MB(리눅스), 임시 폴더 남지 않음 |
| 설치한 도구로 STL 을 쓰는 픽스처(`--heavy`) 전체 인덱싱 | 1~5 완료, 실패 TU 0 · 오류 줄 0 |
| 같은 것에서 `lib/clang/23/include` 를 치움 (대조) | 33/33 TU 실패 (`'stddef.h' file not found`) — 내장 헤더는 꼭 필요하고, 배치가 맞다 |
| 다시 install | 받지 않음 (`= 있음`) |
| 해시를 일부러 틀림 | `[실패]`, 아무것도 설치 안 됨 |
| 네트워크 실패 (닫힌 프록시) | `[실패] URLError`, 종료 1 |
| clangd 는 `CLANGD` 로 이미 있음 | clangd-indexer 와 헤더만 받음 |
| Windows zip 두 개 (로컬 사본으로 다운로드만 바꿔 끼움) | 해시 일치, `bin/clangd.exe` · `bin/clangd-indexer.exe` + 헤더 332개, 110.5MB. **실행은 못 해 봤다** |
| `setup.py <프로젝트>` (온라인) | 1단계에서 도구 설치 → 바로 `index_all.py` 1~5 완료 |
| `setup.py <프로젝트>` (오프라인) | 도구 단계만 `[실패]`+경고, 프로젝트 세팅까지 계속, 종료 0 |
| `uninstall` / `--purge` | 기본은 남김(안내), `--purge` 는 설치한 340개 파일만 지우고 사용자가 둔 파일은 남김 |

검증 안 됨: Windows·맥에서 받은 실행 파일 실행, 사내 프록시(PAC 스크립트는 urllib 이 못 읽는다)·TLS 가로채기 환경, ARM CPU (릴리스는 x86-64).

## 2026-10-06 (6) — Windows 에서 엔진(ue_q)·clangd 소스가 웹뷰에 안 잡힘

보고: Windows 에서 웹뷰 소스 중 `엔진 · 정규식 (ue_q)` · `프로젝트 · clangd` · `엔진 · clangd` 가 안 잡힌다 (`프로젝트 · 정규식 (gq)` 만 잡힘).
사용자 화면·로그는 보지 못했다. 코드에서 이 증상을 그대로 내는 결함 두 개를 찾아 고쳤다.

1. **웹뷰가 시작할 때의 상태를 계속 보여 준다** (Windows 만의 문제는 아니다). 소스의 있음/없음과 엔진 경로는 웹뷰 서버가 뜰 때 한 번 정해지고,
   `index_view.bat` 을 다시 실행해도 같은 프로젝트면 떠 있는 서버를 그대로 연다. setup 직후엔 gq 인덱스만 있으므로
   웹뷰를 먼저 띄우고 `index_build.bat` 을 돌리면 정확히 이 셋이 빠진 채로 남는다. `--engine-root` 로 저장한 엔진 경로도 서버의 캐시 때문에 안 보였다.
   - 재현(리눅스, 합성 픽스처): 웹뷰 시작 → `index_all.py` 1~5 완료 → `/api/info` 가 ue_q·clangd 프로젝트·clangd 엔진 모두 X, `index_view.py` 재실행 뒤에도 X.
   - 고침: 화면을 열 때(`/api/info`) 인덱스 파일의 있음·수정 시각·크기를 보고 바뀌었으면 다시 읽는다 (엔진 경로도 다시 푼다).
   - 고친 뒤 같은 재현: 넷 다 O, 바뀐 것이 없으면 다시 읽지 않는다 (서버 로그에 한 번만).
2. **Windows: 웹뷰가 연 clangd DB 를 `build` 가 바꿔치기하지 못한다.** `ingest` 는 새 DB 를 옆에 만들어 `os.replace` 로 바꿔치는데,
   SQLite 는 파일을 FILE_SHARE_DELETE 없이 열어 다른 프로세스가 열고 있으면 Windows 가 거부한다 → 웹뷰를 띄운 채 다시 만들면 4·5단계 실패.
   - 고침: `swap_in` — 바꿔치기가 거부되면 SQLite backup API 로 기존 파일에 내용을 덮어쓴다.
   - 시험: 리눅스에서 `os.replace` 가 열린 DB 를 거부하도록 바꿔 끼우고(Windows 흉내), 웹뷰가 그 DB 를 연 채로 새 함수를 넣어 `build --mode bg`
     → "바꿔치기 대신 내용을 덮어쓴다", 종료 0, 임시 파일 남지 않음, `cindex.py sym`·웹뷰 검색 모두 새 함수가 나온다.

검증 안 됨: 실제 Windows 에서의 재현·확인. `index_build.bat` 결과 표에서 2·4·5 가 실패였다면 원인이 따로 있다 — 그 표의 이유 칸이 필요하다.

## 2026-10-06 (7) — 엔진 경로를 못 찾는 경우 보강 · 찾아본 곳 출력

보고: 웹뷰를 새로 고쳐도 엔진(ue_q)·clangd 프로젝트·clangd 엔진이 계속 안 뜬다, 프로젝트 정규식(gq)만 잡힌다.
셋 다 엔진 경로가 전제다 — ue_q 와 clangd 엔진은 엔진 폴더를, clangd 프로젝트는 엔진의 UBT 로 만드는 compile_commands.json 을 쓴다.
gq 만 엔진이 필요 없다. 사용자 출력은 보지 못했다.

엔진 찾기가 UE 의 등록 방식 일부만 보고 있었다 (HKLM `<버전>` 키 하나). UE 가 엔진을 찾는 곳을 같은 순서로 보게 했다:
`EngineAssociation` 빈 값 → 프로젝트 위 폴더의 `Engine/`, 그 밖 → HKCU `Builds`(소스 빌드 GUID·사용자 지정 이름) · HKLM `<버전>`(64비트 보기 먼저 —
32비트 Python 은 WOW6432Node 로 돌려져 못 봤다) · `LauncherInstalled.dat`. 못 찾으면 본 곳과 결과를 줄마다 출력한다 (`engine_report`).

시험 (리눅스, 가짜 `winreg` 모듈과 가짜 `LauncherInstalled.dat` — 키 배치는 UE 소스 기준이고 실제 Windows 레지스트리로 확인하지 않았다):

| 경우 | 결과 |
|---|---|
| 등록 정보 없음 | 기본 경로, 본 곳 6줄 + "못 찾음" |
| `LauncherInstalled.dat` 에 UE_5.7 | 런처 설치 목록으로 찾음 |
| HKLM 키가 64비트 보기에서만 보임 | 레지스트리(런처)로 찾음 |
| GUID + HKCU `Builds` | 레지스트리(소스 빌드)로 찾음 → `index_all` 1~5 완료 → 웹뷰 네 소스 모두 O |
| `EngineAssociation` 빈 값, 엔진 폴더 안 프로젝트 | 프로젝트 위 폴더로 찾음 |
| GUID 인데 등록 안 됨 | `index_all` 이 본 곳을 출력, 2 실패·5 건너뜀 |

## 2026-10-06 (8) — compile_commands 만들기가 Clang 구성 요소를 요구하던 문제

보고: Windows 에서 MSVC·C++ 관련 메시지가 났다 (정확한 문구는 못 봤다). 그 뒤 BeginPlay 가 어디서도 안 찾아졌다 — 정규식 인덱스는
타입 선언만 담아 메서드는 clangd 인덱스에만 있는데, clangd 인덱스가 안 만들어져 검색이 정규식 인덱스로 넘어갔다.

원인 (UE 5.5·5.6 UBT 소스 `Modes/GenerateClangDatabase.cs` — 공개 미러에서 읽음): `-Compiler=` 인자가 없으면 `-Compiler=Clang` 을
붙인다. Visual Studio 의 Clang(LLVM) 구성 요소가 없으면 UBT 가 실패 → 3단계 실패 → 4·5 건너뜀. `cindex.py cdb` 는 `-Compiler=` 를 넘기지 않았다.
고침: Win64 에서 `-Compiler=Default`(평소 빌드와 같은 컴파일러) 를 기본으로 넘긴다 (`--compiler` 로 바꾼다). `WindowsCompiler` 열거형에
`VisualStudio` 단독 값은 없어서 `Default` 를 쓴다.

시험 (리눅스, 받은 인자를 남기고 `-Compiler=` 가 없으면 Clang 강제 실패를 흉내 내는 가짜 UBT):

| 경우 | 결과 |
|---|---|
| `index_all` (cdb 없음) | UBT 에 `-Compiler=Default` 가 넘어가 cdb 생성 → 1~5 완료 |
| `--compiler ""` (예전 동작) | 흉내 낸 "Clang x64 must be installed" 로 실패 |
| `--compiler Clang` / `--platform Linux` | `-Compiler=Clang` / `-Compiler=` 안 붙임 |

검증 안 됨: 실제 UBT 가 `-Compiler=Default` 로 만든 `cl.exe @rsp` 항목을 clangd 가 UE 코드에서 제대로 색인하는지 (cl.exe + rsp 자체는 실험실에서 확인),
UE 5.7 의 GenerateClangDatabase 동작.

## 2026-10-06 (9) — compile_commands 만들기가 UHT(GENERATED_BODY) 오류로 실패

보고: `-Compiler=Default` 뒤에도 Windows 에서 3단계가 실패, 메시지는 "GENERATED_BODY 뭐시기" (정확한 문구는 못 봤다).
UE 5.4+ 의 GenerateClangDatabase 는 compile_commands 를 쓰기 전에 코드 생성(UHT)을 돌리고 (`bExecCodeGenActions` 기본 true),
UHT 오류면 데이터베이스를 쓰지 않고 실패한다. GENERATED_BODY 를 말하는 오류는 UHT 가 낸다.

UBT 소스(5.6 미러 `UEBuildTarget.cs`)에서 생성 코드 폴더는 `Intermediate/Build/<플랫폼>/<앱>/Inc/<모듈>` 이고 주석에
"shared between all intermediate environment variants" — GCD 접미사는 오브젝트 중간 폴더에만 붙는다. 그래서 UHT 를 건너뛰어도
include 경로는 마지막 에디터 빌드가 만든 `.generated.h` 를 가리킨다.
고침: `cdb` 가 실패하면 `-NoExecCodeGenActions` 로 한 번 더 한다 (`--codegen auto|on|off`).

시험 (리눅스, UHT 를 돌리면 "Expected a GENERATED_BODY()" 로 실패하는 가짜 UBT):

| 경우 | 결과 |
|---|---|
| `index_all` (cdb 없음) | 첫 시도 실패 → 안내 → `-NoExecCodeGenActions` 로 다시 → cdb 생성 → 4단계 완료 |
| `--codegen on` | 다시 하지 않고 실패 (종료 6) |
| `--codegen off` | 처음부터 건너뛰어 한 번에 성공 |

검증 안 됨: 실제 UBT·사용자 프로젝트의 UHT 오류 문구, 건너뛴 뒤 실제 `.generated.h` 로 색인되는지. UHT 오류가 프로젝트 코드에 있다면
평소 빌드도 실패할 것이다 — 인덱스는 마지막으로 성공한 빌드의 생성 헤더 기준이 된다.

## 2026-10-07 — 웹뷰: clangd 프로젝트+엔진을 하나로

요청: clangd 가 범위별로 나뉘어 한눈에 보기 어렵다 → 합쳐서. 명령줄(`cindex.py`)은 이미 `MultiIndex` 로 합쳐 보고 있었고 웹뷰만 나뉘어 있었다.
`MergedCindexSource` — 검색·상세·참조·그래프(상속·호출·재정의·모듈)·모듈 행렬은 `MultiIndex`, 개요는 두 DB 를 ATTACH 해 심볼·관계·파일을 UNION 으로
한 번만 센다. 파이프라인은 프로젝트 인덱스 기준에 엔진 인덱스 줄을 붙이고, 해부는 심볼이 있는 인덱스, 커버리지·자체 검사는 두 인덱스 결과를 묶는다.
범위별 clangd 는 `aux` 로 남아 선택 목록에서만 빠진다 (정규식↔clangd 대조·질의 세트용). 질의 세트는 정답을 낸 인덱스를 품은 합친 소스를 채점에서 뺀다.

시험 (리눅스, 합성 픽스처, 프로젝트·엔진 clangd 둘 다):

| 확인 | 결과 |
|---|---|
| 검색 BeginPlay | 합침 25 = 프로젝트 16 ∪ 엔진 19 (ID 합집합 25) |
| 엔진 클래스 `UAnimActor` 의 자식 | 합침 `UBigGameUISubsystem` · 엔진만 0 |
| 엔진 `UAnimActor::BeginPlay` 의 재정의한 쪽 | 합침 1 · 엔진만 0 |
| 개요 심볼 · 관계 | 128 · 72 — 파이썬으로 두 DB 를 합집합한 값과 같다 (단순 합은 83+98) |
| 그래프 상속·호출·모듈, 행렬, 파이프라인, 해부, 커버리지, 검사, 참조 원문 | 모두 응답 |
| 엔진 인덱스 없음 (런처 설치 흉내) | "clangd · 프로젝트", 안내 문구, 개요 = 프로젝트 인덱스 |
| 헤드리스 Chromium | 선택 목록 3개(정규식 둘 + clangd), 기본 clangd, 개요에 합침 안내, BeginPlay 25행, JS 오류 없음 (파비콘 404 만) |

## 2026-10-07 (2) — "실패 TU" → "오류 있던 TU"

요청에 따라 표시를 바꿨다 (웹뷰 개요·파이프라인·자체 검사, `cindex.py build`·`status` 출력, 하네스 이벤트). 내부 키 `failed_tu` 는 기존 인덱스와 맞추려고 그대로.
근거 시험 (리눅스, clangd-indexer·배경 색인 둘 다):

| TU 안의 오류 | 오류 뒤 선언 |
|---|---|
| 모르는 타입 (`UnknownTypeX ZzBroken;`) | 색인됨 (`ZzAfterError`) |
| include 못 찾음 (`#include "NoSuchHeader.generated.h"`) | 색인됨 (`ZzAfterFatal`) — "fatal error" 여도 파싱을 이어 간다 |
| UE 매크로 구조(`UCLASS()`·`GENERATED_BODY()` → `CURRENT_FILE_ID_줄_PROLOG`)에서 `.generated.h` 없음 | 클래스 선언·필드 빠짐, .cpp 의 메서드 정의만 남음 (생성 헤더가 있으면 셋 다 색인) |

그래서 "실패"가 아니라 "오류가 있던" TU 다 — 심볼은 대부분 들어가고, 빠지는 것은 생성 헤더가 없는 UCLASS 다.
이전 대화에서 "include 를 못 찾으면 그 지점에서 파싱이 멈춘다"고 설명한 것은 틀렸다 (결과로 UCLASS 가 빠지는 것은 맞다).

## 2026-10-07 (3) — 그림이 `flowchart LR`·`subgraph …` 글자로 보임

보고: 하네스 답변의 그림이 그려지지 않고 mermaid 원문으로 보인다. 원문이 보이는 곳은 둘이다.
1. **Claude Code 대화창** — mermaid 를 그리지 않는다. game-architecture 는 "저장 → render.py --open" 을 규칙으로 두었지만 모델이 지켜야 동작하고, 그 스킬 밖 답변에는 없다.
2. **render.py 가 만든 HTML** — marked·mermaid 를 CDN(jsdelivr)에서만 불렀다. CDN 이 막히면 원문 Markdown 을 그대로 보인다.
   헤드리스 Chromium 에서 외부 요청을 막고 이전 render.py 출력을 열어 보니 `flowchart LR` · `subgraph trig["트리거"]` 가 글자로 나왔다 (재현).

고친 것:
- `scripts/vendor/` 에 mermaid 11.17.2 · marked 12.0.2 동봉 (npm 레지스트리 tarball, integrity 대조, SHA-256 은 vendor/README.md). HTML 은 동봉 파일 → 못 읽으면 CDN.
- Stop 훅 `diagram_view.py`: 답변(`last_assistant_message`, 없으면 트랜스크립트)에 mermaid 블록이 있으면 `.md`·`.html` 로 저장하고 연다.
  게임 프로젝트면 `Saved/ClaudeArch`(Unity `Library/ClaudeArch`), 아니면 `~/.claude/cache/game-harness/diagrams`. 같은 내용은 다시 열지 않는다. 이벤트 `diagram.render`.
- `run_evals.py` 는 `GAME_HARNESS_NO_OPEN=1` 로 돌려 케이스마다 브라우저가 뜨지 않게.

시험 (리눅스, 헤드리스 Chromium, file:// 외 요청 전부 차단):

| 확인 | 결과 |
|---|---|
| 새 render: `flowchart LR`+subgraph · `graph TD`+subgraph+classDef · `sequenceDiagram` | SVG 3/3, 구문 오류 0, 외부 요청 0, JS 오류 0 |
| 이전 render (CDN 만) | SVG 0, 원문 표시 — 보고된 화면과 같다 |
| 동봉 파일 없음 | CDN 두 개를 시도함(차단돼 원문 표시). CDN 이 열린 망에서 그려지는지는 이 환경에서 못 봄 |
| 훅: UE 프로젝트 하위 cwd / 그 밖 / 그림 없음 / 같은 답 두 번 | `Saved/ClaudeArch` / 캐시 폴더 / 아무것도 안 함 / 두 번째는 건너뜀 |
| 훅: `last_assistant_message` 없음 → 트랜스크립트 | 마지막 사용자 입력 뒤 assistant 텍스트만 (tool_result 는 건너뜀), 이전 턴 그림은 안 잡음 |
| 훅: 빈 입력 · 깨진 JSON · 브라우저 없음 | 종료 0 · 종료 0 · "열지 못했다 … 직접 연다" 메시지 |
| 훅: 프로젝트 폴더에 못 씀 (`Saved` 가 파일) | 캐시 폴더에 저장, 같은 답 두 번째는 건너뜀 |
| install `--apply-settings` / uninstall | Stop 에 등록(사용자 Stop 훅 유지) / 우리 것만 해제 |
| 모니터 mod | `claude plugin validate` 통과, 테스트 5/5 (라벨 `그림 렌더 (브라우저)`) |

## 2026-10-08 — clangd 인덱스 조회 속도 P0~P1 (reports/엔진 규모 clangd 인덱스 조회 속도.md)

원인: 합쳐 보기(MultiIndex)가 두 인덱스에서 참조를 최대 100만 행씩 파이썬으로 가져와 위치로 중복을 빼고 잘랐다. 참조가 많은 심볼일수록 비례해서 느렸고,
DB 하나에 100만을 넘는 심볼은 개수도 잘렸다. 고친 것:
- **P0**: `symbols(scope)` 인덱스, 파일 이름 조회는 파일 표부터(`CROSS JOIN`), 호출자는 SQL `GROUP BY … LIMIT` + 이름 일괄 조회, 접두 일치 먼저, 적재 끝 `ANALYZE`, 실행 계획 단언 시험
- **P1**: 파일 id 경로 순 + refs 를 (심볼, 파일, 줄, 열) 순서로 다시 쓰기 + `refs(sym, file, line, col)` 인덱스(keyset 커서), 요약 표(`sym_stats`·`sym_callers`·`sym_modules`),
  **파일 소유권 분할**(엔진 인덱스가 참조를 가진 파일은 엔진만 답한다 — clangd MergedIndex 규칙), 옛 인덱스를 다시 쓰는 `cindex.py optimize`(index_build 6단계),
  에이전트용 출력(`refs`: 총계·인덱스별 내역·사용 모듈 상위·표본·`[잘림]` 줄과 `--cursor`, `--module`·`--path` 로 좁히기)
- 읽기 연결을 autocommit 으로 — temp 표에 쓴 뒤 트랜잭션이 열린 채 남아 다른 프로세스의 인덱스 고치기가 "database is locked" 로 막히던 것을 시험에서 찾았다

정확성:

| 확인 | 결과 |
|---|---|
| `tests/test_cindex_query.py` — 합성 원본 표, 정답은 "파일마다 주인 하나" 규칙으로 파이썬에서 직접 셈 | 9/9 통과. 참조 목록·순서·개수·사용 수·호출자·호출자 수·모듈·파일·피호출, 커서(1·3·7개씩) 끝까지 = 한 번에 받은 목록 |
| 같은 시험의 세 경로 | 빌드 때 표시한 소유권 · 조회 때 계산(엔진 인덱스가 바뀜) · 옛 스키마(요약 표 없이 SQL) — 모두 같은 답. 프로젝트만 볼 때 'own' 요약 표를 안 쓰는 것도 확인 |
| 실행 계획 단언 | 경로 순 참조가 `refs_sym_file` 로 정렬 없이, sym 으로 시작하는 refs 인덱스는 하나, 요약 표 조회·`members`·`file`·접두 검색이 인덱스를 탄다 |
| 실제 clangd 23.1.0 출력 (합성 UE 구조 175 TU, 엔진·프로젝트 인덱스) | 심볼 885개 참조·개수·호출자가 직접 센 정답과 불일치 0. 분할로 잃는 참조 0 (옛 위치 중복 제거와 총계 5,366 같음) |
| 같은 픽스처에서 `--mode bg` 프로젝트 빌드, 엔진 다시 빌드 → 프로젝트 소유권 자동 재계산, `index_all.py` 6단계, `optimize --force` | 동작 |
| 웹뷰 API (합친 clangd · 범위별 둘) 검색·상세·참조·그래프 3종·개요·파이프라인·행렬·해부·검사·커버리지, 질의 세트 | 모두 응답. 합친 개요의 참조 수가 6,298(두 인덱스 단순 합) → 5,366(소유권 기준) |

속도 (리눅스, SQLite 3.45.1, 합성 — 엔진 심볼 100만·참조 1천만, 프로젝트 참조 150만 중 50만은 엔진 파일 3,000개와 겹침. 각 1회, 데운 캐시):

| 조회 (합쳐 보기) | 옛 코드 | 새 코드 · optimize 전 | 새 코드 · 스키마 2 |
|---|---|---|---|
| 최다 참조(340만) refs 60 / 개수 / 호출자 상위 60 | 27.0s / 26.1s / 51.5s | 275ms / 272ms / 3.9s | **15ms / 0.1ms / 1.5ms** |
| 참조 3만 refs 60 / 개수 / 호출자 상위 60 | 233ms / 208ms / 1,455ms | 8.5 / 6.7 / 66ms | **0.7 / 0.1 / 2.3ms** |
| 참조 1천 같은 셋 | 9.7 / 6.9 / 52.7ms | 1.6 / 0.3 / 5.2ms | 0.8 / 0.1 / 2.8ms |
| members / file | 1,839 / 1,095ms | 1,818 / 7.7ms | **0.4 / 7.6ms** |
| impact (클래스) | — | 1,854ms | 3.1ms |
| find 일치 없음 / 접두 | 304 / 253ms | 339 / 283ms | 352 / 293ms (그대로 — FTS5 는 P2) |

- 웹뷰 상세 클릭 한 번(호출자 60 + 참조 60 + 개수)은 최다 참조 심볼에서 옛 코드 약 105초 → 약 17ms.
- optimize 비용: 엔진 인덱스 98초(표 복사 28초), 1.37GB → 1.50GB. 프로젝트 인덱스 16초. `build` 는 적재 끝에 같은 일을 한다.
- 조사 보고서의 "같은 DB 두 번" 측정(45s)과 옛 코드 수치가 다른 것은 이번에는 실제 두 인덱스 쌍(프로젝트 몫이 먼저 차는)으로 쟀기 때문이다.

## 2026-10-14 — 실제 UE 5.7 · Windows (MNYS): 응답 파일 따옴표 · 런처 설치 엔진의 엔진 cdb

처음으로 실제 UE 프로젝트(MNYS, UE 5.7 런처 설치, MSVC 14.44, Windows 11, 16스레드 · 32GB)에서 clangd 단계를 끝까지 돌렸다.

**1. 프로젝트 인덱스가 비어 있었다.** 10-07 에 만든 MNYS clangd 인덱스는 412 TU 중 389 가 오류, 색인 15초, 심볼 3.7만 · 파일 833 이었다.
clangd 로그: `cannot not open file '"C:/…/X.cpp.obj.rsp"': invalid argument`. `cindex.py cdb` 의 항목은 `cl.exe @"…obj.rsp"` 인데
`entries_of` 가 `shlex.split(posix=False)` 로 나눠 `@"…"` 의 따옴표가 인자에 남았다(토큰 전체가 따옴표일 때만 벗겼다).
고침: `cindex_speed.split_windows` (CommandLineToArgvW 규칙). 같은 TU 하나를 clangd-indexer 로: 13.7초, 최대 575MB, RIFF 12.5MB, 오류 2줄(프로젝트 코드의 include 누락).

| MNYS 프로젝트 인덱스 (`index_all.py --jobs 8`, `--mode bg`) | 고치기 전 (10-07) | 고친 뒤 |
|---|---|---|
| 색인 시간 | 15초 | 1,361초 (TU 412, 전부 재색인 — 플래그 변경으로 잡힘) |
| 오류 있던 TU | 389 | 178 (원인은 따로 보지 않았다 — 표본은 유니티 · PCH 밖에서 드러난 include 누락) |
| 심볼 · 참조 · 관계 · 파일 | 3.7만 · 21.7만 · 563 · 833 | 33.7만 · 214만 · 2.3만 · 6,394 |
| `derived UGameplayAbility` (엔진 클래스 → 프로젝트 자식) | — | 4개(2단계), 0.1초 |

**2. 런처 설치 엔진에는 엔진 cdb 가 없다.** `GenerateClangDatabase` 결과에도, cindex.md 2절이 안내하던 VS Code 생성기의
`.vscode/compileCommands_<이름>.json` 에도 엔진 `.cpp` 항목이 0개였다(`-projectfiles -VSCode -game -engine -rocket`, 항목 1,211개 전부 프로젝트).
대신 생성기는 타깃이 쓰는 모든 모듈의 rsp(`compileCommands_<이름>/<모듈>.<번호>.rsp`, `/I` 575줄 + `/FI` 2줄, `/D` · `/std` 없음)를 쓴다.
`engine_cdb.py` 가 그 rsp 에 엔진 모듈 폴더의 `.cpp` 를 붙여 항목을 만든다(다른 플랫폼 폴더 · 안에 든 다른 모듈 제외). 프로젝트에 `.vscode` 를 만들지 않게
뼈대 복사본(.uproject · Config · Source · Plugins 의 소스, 10.8MB)에서 UBT 를 돌린다(31초). MNYS 기준 엔진 모듈 847 · TU 23,602, 엔진 밖 모듈 118.

런처 엔진은 `.generated.h` 만 싣고 `.gen.cpp` 는 없다(엔진 `Engine` 모듈 UHT 폴더: generated.h 1,458 · gen.cpp 0) → `#include UE_INLINE_GENERATED_CPP_BY_NAME(X)`
가 TU 마다 fatal error 가 되고, 유니티 묶음이 전부 "오류"로 잡혀 원래 TU 로 다시 돈다(시험 1: 묶음 18/18 → TU 140 재색인, TU 하나 약 2분).
빈 `X.gen.cpp` 13,893개 폴더를 `/I` 로 붙여 막았다.

| 시험 (엔진 모듈 일부 → 임시 DB) | 결과 |
|---|---|
| 1: GameplayAbilities 140 TU, indexer `--unity 8 --jobs 8`, 빈 .gen.cpp 없음 | 묶음 18개 107초, 18개 전부 `.gen.cpp` fatal error → 재색인으로 넘어가 중단. clangd-indexer 최대 8.0GB |
| 2: AIModule · EnhancedInput · GameplayAbilities · GameplayTags 353 TU, `--mode bg --unity 8 --jobs 8`, 빈 .gen.cpp 있음 | 묶음 46개, 414초, 오류 난 묶음 1개(풀어서 다시), clangd 최대 11.6GB. 심볼 19.8만 · 참조 141만 · 파일 3,737, DB 262MB |

전체 엔진(묶음 3,399, `--mode bg --jobs 6`)은 이 기록을 쓰는 동안 돌고 있다 — 처음 40분 속도로 약 14시간. 결과는 아직 없다.

시험: `tests/test_cindex_speed.py`(명령줄 나누기 4), `tests/test_engine_cdb.py`(가짜 엔진 폴더로 합성 · 빈 .gen.cpp 2) 통과.
`tests/test_cindex_query.py` 는 Windows 에서 9개 중 4개가 임시 폴더 정리(`PermissionError: WinError 32` — 열린 sqlite)에서 ERROR — 이 변경과 무관해 보이지만 고치지 않았다.

## 2026-10-16 — 훅 정리: 매몰 경고 · 그림 열기를 게임 프로젝트로 좁힌다

근거(하네스 이벤트 로그 `events.jsonl`, 10-07 ~ 10-16 약 10일, 726건): `stuck.warn` 514건(전체의 71%)으로 가장 많았고,
그중 473건(92%)이 게임이 아닌 릴레이 작업 폴더(`workspace`), 21건이 게임 아닌 다른 폴더였다. MNYS 는 8건.
경고의 종류는 전부 "같은 파일을 N회 수정"이었고, 대화 기록으로 보면 문서(설계 초안 · 메모)를 고쳐 쓰는 일에서 났다.
설정이 전역(`~/.claude/settings.json`)이라 하네스의 훅이 게임과 무관한 세션 — 다른 저장소의 캠페인 런까지 — 에 경고 문구를 맥락으로 넣고 있었다.

고친 것:
- `stuck_watch.py`: 게임 프로젝트(`game_context.detect`)가 아니면 아무것도 안 한다. "같은 파일 N회 수정"은 코드 파일(`CODE_EXT`)만 센다. 셸 연속 실패 신호는 그대로.
- `diagram_view.py`: 게임 프로젝트가 아니면 아무것도 안 한다(게임 아닌 세션에서 브라우저가 뜨지 않게).

시험: `skills/game-bootstrap/tests/test_hook_scope.py` 2/2 — 게임 · 코드 5회 → 경고 / 게임 · 문서 5회 → 없음 / 게임 아님 → 없음,
그림: 게임 아님 → 아무것도 안 함 / 게임 → `Saved/ClaudeArch` 에 HTML.
설치본(`~/.claude/hooks/`)은 복사라 `install.py --force` 를 다시 돌려야 반영된다.

## 2026-10-17 — gq 가 소스 안 `Library` 폴더를 통째로 빼던 문제 · cindex 시험의 Windows 정리 오류

- MNYS 위키를 만들다 `Source/MNYS/Public/Library/YSBlueprintFunctionLibrary.h` 의 `UYSBlueprintFunctionLibrary`(피해 공식 `GetFinalDamage` 등)가 gq 인덱스에 없는 것을 발견했다.
  원인: `SKIP_DIRS` 의 `Library`(Unity 캐시) · `Temp` · `Logs` · `obj` · `Build` 를 깊이와 상관없이 뺐다. → 이 다섯은 **프로젝트 루트 바로 아래일 때만** 뺀다(`ROOT_ONLY_SKIP`). `Saved` · `Intermediate` · `Binaries` 등은 플러그인 안에도 생기므로 그대로 어디서든 뺀다.
  시험: `skills/game-onboard/tests/test_gq_skip.py` — 소스 안 Library · Build 는 들어오고, 루트 Library · 어디서든 Intermediate 는 빠진다. 고치기 전 코드에서는 실패.
- `tests/test_cindex_query.py` 의 Windows 오류 4건(10-14 기록, `WinError 32` — 열린 sqlite 를 임시 폴더 정리에서 못 지움): 시험이 연 `Index` 연결을 tearDown 에서 닫는다. game-onboard 시험 전부 OK.

## 2026-10-17 (2) — setup 이 위키 하네스까지

- `setup.py`: jokate-wiki 를 찾으면(환경변수 `JOKATE_WIKI_DIR` → 이 폴더 옆 → 이 폴더 안) 위키 하네스를 설치하고, 프로젝트 세팅 뒤 `wq.py setup` 으로 그 프로젝트의 위키(면담 답 초안 · 뼈대 · 세션 시작 훅, AI 없음)까지 만든다. 없으면 한 줄 안내 후 건너뛴다. `--no-wiki` 로 끈다.
- 시험: `skills/game-bootstrap/tests/test_setup_wiki.py` (찾는 순서 · 파일 둘 다 있어야 함). `wq.py setup` 자체 시험은 jokate-wiki 쪽(test_wq_setup · test_install).

## 2026-10-17 (3) — setup 에서 clangd 프로젝트 인덱스 처음 만들기

- `index_all.py --project-only`: 엔진 단계(2 엔진 좌표 · 5 엔진 clangd)를 건너뛰고 프로젝트 인덱스만(gq · cdb · clangd 프로젝트 · optimize).
- `setup.py`: UE 프로젝트에 clangd 인덱스가 없으면 묻고(창이 없으면 묻지 않음) 백그라운드로 `index_all.py <프로젝트> --project-only` 를 띄운다. 로그 `~/.claude/cache/game-harness/index_build_<프로젝트>.log`. `--clangd` · `--no-clangd`.
- 짝 변경(jokate-wiki): 세션 시작 drift 훅의 cindex 갱신이 `cindex.py --mode bg`(하위 명령 없음 — argparse 오류)로 늘 실패하던 것을 `build --root P --mode bg` · `cdb --root P` 로 고치고, clangd 인덱스가 있고 소스가 그보다 새로울 때만 띄운다.
- 시험: `test_setup_wiki.py` ClangdOptionTest 3개. 실제 색인은 돌리지 않았다(MNYS 는 이미 인덱스가 최신).

## 2026-10-20 — 그림 스킬(diagram-design) 연결 · 구조 그림 HTML 은 요약 먼저

- 사용자: "HTML 이 난잡하게 써지는 거 같은데 짧게 요약해서 보여 주는 게 좋겠다 / 문서가 너무 길어 볼 때마다 불편하다".
- `render.py`: game-architecture 답변이면 **선택지 · 그림을 맨 위**, 요청 축 · 확장 지점 · 신호는 접힌 `<details>` '근거'로(`--full` 로 끔). 다른 글은 그대로. 시험 `skills/game-architecture/tests/test_render.py` 3개.
- game-architecture SKILL: diagram-design 이 있으면 보여 줄 그림은 그 스킬로(현재 구조 = architecture, 선택지 Before/After = architecture-delta, 노드 12개 이하, 한 장에 그림 하나 + 요약 3줄). 기록 .md 의 mermaid 는 원본으로 둔다.
- `setup.py`: 옆 폴더(또는 `DIAGRAM_DESIGN_DIR`)의 diagram-design 을 `~/.claude/skills/diagram-design` 으로 링크. 시험 DiagramDesignTest.
- 설치 전 점검: 스킬 스크립트 6개는 표준 라이브러리만(네트워크 · 외부 실행 없음), PNG 내보내기만 Playwright(설치 안 함).

## 2026-10-20 (2) — 구조 문서를 훅에서 · 줄글 대신 판단 재료로

- 사용자: "하네스 훅에 넣어 달라 / 구조 문서 만들 때 잘 보게 / 구구절절 줄글이라 읽고 뭐가 맞는지 알기 어렵다". 예로 든 문서: 260줄, 한 줄 최대 436자, 결론 · 선택지에 파일:줄 근거가 섞임.
- Stop 훅 `diagram_view.py`: 답변 속 그림에 더해 **최근 1시간에 저장한 구조 문서**(`ClaudeArch/*.md`, 그림 있음, HTML 이 없거나 더 오래됨)를 렌더해 연다(최대 3개). 모델이 render.py 를 빠뜨려도 열린다. 시험 test_hook_scope 3개.
- `render.py` 기본 보기:
  - game-architecture 문서 → 한눈에 · 선택지 · 그림 · 결정할 것을 위로, 나머지는 접힌 '근거'. 제목 앞 번호(`## 6. 선택지`)는 무시한다.
  - 그 밖에 그림이 든 글 → 제목 · 요약 3줄 · 그림, 나머지는 '전체 내용'으로 접기.
  - 보이는 부분의 120자 넘는 줄은 첫 문장만 남기고 '더보기'로 접는다. 그림은 누르면 원래 크기.
  - CLI 끝에 `읽기 점검: 첫 화면 N줄(기준 30, 그림은 1줄) · 긴 줄 M개(기준 0)` — 넘으면 모델이 고쳐 다시 저장한다.
- game-architecture SKILL: **읽기 규칙** 7개(첫 화면 30줄 · 한 줄 한 사실 120자 · 줄글 금지 · 파일:줄은 근거 표에만 · 확신은 표 열 · 구현 설계는 고른 뒤 별도 문서 · 읽기 점검), 선택지는 표 한 장, 출력 형식을 한눈에 → 선택지 표 → 그림 → 결정할 것 → 근거로.
- 예시 문서로 확인: 원래 형식 점검 47줄 · 긴 줄 23개 → 새 형식으로 다시 쓰면 22줄 · 0개. 브라우저에서 그림 2장 렌더, 오류 0.
- 시험: test_render 11개, test_hook_scope 3개, 하네스 전체 시험 OK.
- 이어서 사용자 "근거까지만 넣어 놓자": 구조 조사 문서는 '근거' 절에서 끝난다(설계 노트 · 검증 기준 · 범위 밖 · 부록 금지 — 고른 뒤 5단계 계획에서). 읽기 점검에 `근거 밖 절 N개(기준 0)` — 예시 원본 7개, 새 형식 0개. 시험 test_render 12개.

## 2026-10-20 (3) — 질문은 표로 · 구조도는 diagram-design Before/After 를 반드시

- 사용자: "구조를 잡다가 질문이 필요하면 질문 리스트로 가독성 좋게 / 구조도는 반드시 그려 줘야 한다 (Before After) — 그 구조도 그려 주는 것 활용".
- game-architecture SKILL: '질문 쓰는 법' — `| # | 질문 | 갈래 | 답에 따라 바뀌는 것 |` 표 하나, 한 행 한 줄, 갈래 2–3개, 막는 질문을 위로, 5개 이하. 조사 중 막히면 그 자리에서 표로 묻는다. 문서 절 '결정할 것' → '질문'.
- 구조도 필수: 선택지마다 diagram-design `architecture-delta` 한 장(Before = 지금, After = 그 선택지), `<문서 이름>-구조-<선택지>.html` 로 문서 옆에. 없으면 setup.bat 안내 후 Mermaid 로 대신.
- `render.py`: 문서 옆 구조도를 '그림' 절에 iframe 으로 끼워 넣고(같은 출처면 높이를 그림에 맞춤), 그 절의 Mermaid 는 접힌 'Mermaid 원본'(코드)으로. 읽기 점검에 `구조도 N장(기준 1 이상)`.
- Stop 훅: 구조도를 나중에 그려도 문서를 다시 렌더해 끼워 넣고, 기준을 넘으면 읽기 점검 줄을 알린다.
- 실물 확인: 예시 문서의 선택지 C 를 diagram-design 으로 그림(컴포넌트 4 · 관계 4 · 변경 7) → verify-architecture-delta · verify-geometry · self_check 모두 0건. 문서에 끼워 넣은 HTML 을 웹 서버로 열어 iframe 로드 · 높이 762px 맞춤 확인(화면 캡처는 패널이 접혀 못 함).
- 시험: test_render 17개, test_hook_scope 4개.

## 2026-10-20 (4) — 문서 HTML 을 보기 좋게 · 다크 모드

- 사용자: "HTML 이 딱딱하다, 예쁘게 / 다크 모드 지원".
- `render.py` 페이지 틀: 절마다 카드, '한눈에 · 결론' 은 강조 카드, 표는 둥근 테두리 · 머리줄 · 줄 강조, 접힌 근거는 펼침 카드, 글꼴 Pretendard(CDN, 없으면 맑은 고딕).
- 다크 모드: 시스템 설정을 따르고 오른쪽 위 버튼으로 자동 → 밝게 → 어둡게(브라우저에 기억). Mermaid 는 테마(neutral / dark)에 맞춰 다시 그리고, diagram-design 구조도는 어두울 때 색을 뒤집는다.
- 구조도를 iframe 대신 **SVG 로 문서에 바로** 넣는다(diagram-design `export_svg.py`, 결과는 옆에 `.svg` 로 두고 바뀔 때만 다시 만듦) — iframe 은 폭이 모자라 After 패널이 잘렸다. 못 꺼내면 iframe. 누르면 원래 크기, 캡션은 SVG 제목.
- 틀 채우기를 `str.format` 에서 `page()`(자리 한 번에 바꾸기)로 — CSS · JS 의 중괄호를 두 겹으로 쓰지 않는다.
- 확인: Edge 헤드리스로 밝게 · 어둡게 캡처 — 카드 · 표 · 구조도(Before · 바뀌는 것 · After 모두 보임) · Mermaid 어두운 테마 확인. 시험 test_render 19개, test_hook_scope 4개.

## 2026-10-20 (5) — 코드를 무엇으로 찾았나: 모니터 띠 · 이력 페이지 · 세션 라우팅

- 사용자: "clangd 인덱스가 많이 안 불리는 것 같다 / 하단에 쥐똥만하게 나온다 — 클로드 코드 mod 로 확실히 알 수 있게, 이력은 상세 페이지로".
- 실측(MNYS 실제 세션 61개, 대화 기록): clangd 0 · 위키 0 · gq 17 · ue_q 285 · grep 714 · 파일 읽기 336 — 인덱스 비율 22%. clangd 프로젝트 인덱스가 제대로 생긴 10-14 뒤에도 grep 만 썼다. game-onboard 스킬은 0회 불림.
- 원인: 세션 시작 라우팅이 "구조 질문 → game-onboard" 스킬 이름만 줬다. 스킬을 안 부르면 모델은 인덱스 명령을 모른다.
- `game_context.py`: 있는 인덱스만 골라 "어디에 있나 → gq.py find · 누가 부르나/재정의/영향 → cindex.py callers/derived/impact · 구조/사양 → 위키 index.md · 나머지만 rg" 를 명령 줄 그대로 넣는다. MNYS 에서 그 명령이 cwd 그대로 도는 것 확인. 시험 test_game_context 4개.
- `game-harness-monitor` mod: 도구 호출을 인덱스(gq · clangd · 위키 · ue_q) 대 직접(grep · 찾기 · 읽기)으로 세어 **프롬프트 위 띠**로 보인다(게임 프로젝트). clangd 인덱스가 있는데 0회 · grep 5회 이상이면 노란 경고. clangd · 위키를 처음 쓰면 토스트. `/harness` 패널에 탐색 막대 · 최근 탐색. `/harness-history` 는 세션별 탐색 · 하네스 기능 · 최근 기록 HTML(다크 모드)을 만들어 연다 — 지난 세션은 `search_history.py` 가 대화 기록에서 센다(캐시). 시험 10개, `claude plugin validate` 통과.
- 확인: 실제 MNYS 기록으로 이력 페이지를 만들어 Edge 헤드리스로 밝게 · 어둡게 캡처. 띠는 다음 세션부터 보인다(mod 는 세션 시작 때 읽힌다).

## 2026-10-20 (6) — 그림 형식은 "무엇이 바뀌나" 로 고른다 · 모니터 띠 나눠 쓰기

- 사용자: "무조건 아키텍처로 뽑는다 — 구조를 뽑아 달라 한다고 아키텍처가 아니라, 기존에서 어떻게 바뀌는지에 맞는 다이어그램을 골라야 한다 (diagram-design 은 형식이 많다)".
- `references/diagram-types.md`: 바뀌는 것 → 형식 표 12행(연결 → Architecture delta, 클래스 정의 → UML class, 상태 → State machine, 순서 → Sequence, 판정 → Flowchart, 데이터 → ER, 흐름 → Data flow, 의존 → Dependency, 계층 → Layer stack, 소유 → Nested, 인계 → Swimlane, 이관 → Timeline) + 파일 표기. 그림 절 첫 줄에 `바뀌는 것: … → 형식`, 한 문서 두 형식까지, 사용자가 말한 형식 우선, 전 · 후 두 장은 같은 배치.
- SKILL 4절 · 출력 형식 · 파일 이름(`<문서>-구조-<선택지>-<형식>[-전|-후].html`) · render.py 읽기 점검 문구.
- 확인: Sonnet 에게 규칙만 주고 시나리오 6개(보스 페이즈 · 히트 판정 · DataTable · 초기화 순서 · 상속 → 컴포넌트 · 서브시스템 참조)를 고르게 함 → State machine · Flowchart · ER · Sequence · UML class · Architecture delta, 6/6. 지적된 두 가지(파일 표기가 sequence 만 예시, "컴포넌트로" 가 두 행에 걸침)를 고쳤다.
- 모니터 mod: 프롬프트 위 띠가 내 줄만 돌려주어 아래 플러그인의 띠를 가렸다 → next(e) 로 받은 띠를 내 한 줄 밑에 둔다. 시험에 "다른 플러그인 띠가 함께 보이는지".

## 2026-10-22 — clangd 가 있는데 grep: 경고를 코드 grep 만으로 · grep 순간에 cindex 안내 · cindex 결과 정리

- 사용자: "clangd 를 제대로 참고 안 하는 것 같다 — 쓸 때 clangd 가 있는데 grep 을 쓴다, 이게(경고) 계속 뜬다".
- 실측(MNYS 대화 기록 10-20~22, 세션 52): grep 202회 중 대부분이 코드가 아니었다 — `Saved/Logs` 의 로그 줄(LogYSMeasure · LiveCoding), `Docs` 의 기획 용어, `git log | grep`. 그것까지 세서 노란 경고가 늘 떴다. 소스 심볼 grep(FYSInputHistory · FYSPlaybackCondition_ActorInDistance · DispatchNext …)은 일부였다.
- cindex 를 써 봐도 grep 으로 돌아갈 이유가 있었다: `refs FYSInputHistory` 의 경로 순 표본 8개가 전부 `Intermediate/…/YSStruct.gen.cpp`(참조 22 중 11), `callers BeginPlay` 는 같은 이름 40개 중 엔진 `APawn::BeginPlay` 를 골라 "호출자 0".
- `cindex.py`: refs · callers 가 생성 코드(`Intermediate/` · `.gen.cpp` · `.generated.h`)를 기본으로 빼고 "생성 코드 N개는 뺐다 — 보려면 --generated" 한 줄(`--path` 를 주면 따른다). 같은 이름이면 종류 다음으로 프로젝트 심볼이 엔진 것보다 앞(`rank`), 후보 줄에 프로젝트 후보 이름을 4개까지. MNYS: `refs FYSInputHistory` → 참조 11(전부 Source) · 0.2초, `callers FYSPlaybackCondition_ActorInDistance` → 호출자 1(생성 코드 10 뺌), `callers BeginPlay` → `AYSMonster::BeginPlay` + 프로젝트 후보 14. 시험 test_cindex_query 12(새 3).
- `game-harness-monitor`: grep 을 코드 검색일 때만 센다(`grepTarget` — Source · Plugins · .h/.cpp/.cs 대상이면 코드, 로그 · 문서 · 설정이면 아님, 앞 명령 출력만 거르면 아님, 대상이 없으면 패턴이 C++ 심볼처럼 보일 때만). 같은 기록에서 grep 202 → 99, 경고 세션 7 → 5. 소스 심볼 grep 이면 그 이름을 `cindex.py sym` 으로 확인하고 프로젝트 심볼이면 결과 뒤에 context 한 줄(`cindex.py refs <심볼>` 절대 경로 · callers · derived · impact) — 심볼마다 한 번, 세션당 3번 · 조회 8번까지, 엔진 심볼([E])은 ue_q 몫이라 안 붙인다. 시험 13(새 3), `claude plugin validate` 통과. `search_history.py` 도 같은 규칙(캐시는 규칙 판 `RULES=2` 로 다시 센다).
- `game_context.py`: 코드 찾기 줄을 "클래스 · 함수 · 구조체 이름을 grep 하기 전에: 쓰는 곳 refs …" 로, cindex 경로를 절대 경로로(PowerShell 은 python 인자의 `~` 를 풀지 않는다). 시험 test_game_context 4.
- 못 한 것: 대화형 세션에서 안내 줄이 실제로 모델을 cindex 로 돌리는지(다음 MNYS 세션들의 띠 · `/harness-history` 로 본다), `tsc` 타입 검사(이 PC 에 TypeScript 없음).

## 2026-10-22 (2) — Harness² 감사: 안 쓰는 것 빼기 · 대조 시험 · 경험 문서 · 항상 글 예산

- 사용자: 논문 Harness²(arXiv 2610.14224, 하네스 수정안을 같은 과제로 대조해 합치고 근거 있는 교훈만 경험 문서로)를 보고 "도입할 수 있는 영역과 삭제해도 되는 부분 검증" → "전부 진행".
- 감사(돈 안 듦, 이벤트 로그 10-07~22 · MNYS 대화 기록 127세션): handoff 0회(프롬프트마다 실행) · diagram_view 0회(렌더 흔적 0) · game-patterns 스킬 0회(description 992 B, 하네스 스킬 중 가장 김) · MNYS 에서 gq 25회 대 `Tools/mnys_q.py` 441회(세션마다 둘 다 색인) · 라우팅이 CLAUDE.local.md 와 game_context 두 곳(구조 질문이 위키 vs game-onboard 로 엇갈림) · `index.clangd` 8/8 '실패'는 오류 있던 TU 때문이었고 색인은 끝나 있었다 · MCP 가드 규칙 7개 0회 발동. 하네스 몫 항상 글 8,194 B.
- 뺀 것: `handoff.py` · `diagram_view.py`(install.py `OBSOLETE_HOOKS` 가 settings 등록과 `~/.claude/hooks` 파일을 지운다 — 이 PC: SessionStart · UserPromptSubmit · Stop 항목 3개 지움, 파일은 `.removed`), game-patterns 스킬(`OBSOLETE_SKILLS`, 내용은 `game-architecture/references/patterns/`, description 에 패턴 질문 트리거만 더함). 매몰 경고 문구는 `[RESET]` 대신 "멈추고 /clear". `index.clangd` 는 색인이 끝나면 ok.
- 대조 시험(새 `tools/harness_probe.py`: 팔마다 스냅숏 복사 · overlay · 위키 사본, 정답지 재현율 + run_evals 채점 + 비용 · 도구 사용, `EXPERIENCE.draft.md`): MNYS 10-17 스냅숏, 정답지 8과제 × 2 + 스킬 사례 5, Sonnet. X(지금) 재현율 0.908 · $0.356 · cindex 22 · Grep 28 / Y(라우팅 한 곳 · 위키 먼저 · cindex 줄 줄임) 0.920 · $0.360 · cindex 11 · Grep 41, 스킬 사례 둘 다 맞는 스킬 5/5 / Z(Y + cindex 줄 그대로 + "코드 세부는 cindex") 0.961 · $0.358 · cindex 22 · Grep 27 → Z 채택(`game_context.routing_lines`). 새 프로젝트 fixture 3개(run_evals): 템플릿 라우팅 절을 한 줄 안내로 바꿔도 8/8($1.10 → $0.96), 더 줄인 지금 문구로도 8/8 · $0.96. 시험 비용 합 약 $25.
- 들인 것: ㉮ 대조 시험 도구 · ㉯ 경험 문서 `docs/experience/`(목차 + 항목 4: routing-commands · tool-output-noise · prune-unused · routing-single-source)와 MCP 실패 → `.claude/mcp_guards.pending.json` 가드 규칙 후보(같은 종류는 한 줄 · 횟수, 규칙으로 올리는 것은 game-mcp 가 사용자와, 세션 안내에 후보가 있을 때만 한 줄) · ㉰ `tools/context_budget.py`(하네스 몫 한도 7,000 B) + 시험(스킬 description 합 ≤ 4,000 B · 세션 안내 ≤ 1,800 B · 템플릿 라우팅 절 ≤ 300 B).
- MNYS(로컬 파일만, git 제외 목록): `.claude/session_start.json` 에서 gq 색인 뺌, `CLAUDE.local.md` 라우팅 절을 한 줄 안내로(백업 `~/.claude/cache/game-harness/mnys-*.bak-20261022`). 항상 글 하네스 몫 8,194 B → 6,935 B.
- 시험: 파이썬 전부 · 모니터 mod 13. 못 한 것: 대화형 세션의 효과(다음 MNYS 세션들), 스킬 사례를 Z 로 다시 돌리지 않음(라우팅은 Y 와 같다), 과제 수가 적어 ±0.05 재현율 차이는 잡음.

## 2026-10-22 (3) — 큰 프로젝트에서 느림: 배경 색인을 조용히 · 하나만

- 사용자: "프로젝트가 크니까 한번 읽는데 오래 걸린다 — 다른 곳에서 쓰는데 느린 것 같다".
- 이 PC(MNYS)에서 잰 것: 세션 시작 game_context 1.0초 · session_start 2.0초(mnys_q 1.2 · wq drift 0.7) · evidence roots 0.8초, cindex 조회 0.1~0.4초, 정답지 과제 한 질문 평균 40초(그중 모델 응답 35초 · 10.8턴). 느린 곳 없음 — 다른 PC 의 큰 프로젝트는 못 쟀다.
- 큰 프로젝트에서 느려질 곳: 위키 하네스의 세션 시작 훅이 소스가 인덱스보다 새로우면 `cindex.py build --mode bg` 를 띄우는데, clangd 가 코어 전부 · 보통 우선순위로 돌았고(헤더 하나 바꾸면 그것을 포함한 TU 전부 재색인), 세션을 열 때마다 또 띄울 수 있었다(잠금 없음).
- `cindex.py build --mode bg`: 기본은 조용히 — `-j` 코어 절반, clangd 프로세스 BELOW_NORMAL(POSIX nice 10). 스레드 I/O 까지 낮추는 clangd 자체 옵션(low)은 너무 느려 그대로 normal. `--fast` 면 예전처럼 전부. 프로젝트마다 `bg.lock`(pid · 시각) — 살아 있는 색인이 있으면 이번 실행은 바로 끝난다(12시간 넘은 잠금 · 죽은 pid 는 넘어간다). Windows 에서 pid 확인은 OpenProcess — `os.kill(pid, 0)` 은 Windows 에서 프로세스를 끝내므로 쓰지 않는다. `index_build.bat`(사람이 기다림)은 `index_all.py --fast`.
- 확인: MNYS 에서 띄우니 clangd PriorityClass BelowNormal · -j 8(16코어), 그동안 두 번째 실행은 "이미 배경 색인 중 … 건너뛴다".
- 재 보니 더 큰 낭비: 바뀐 파일 0 인데도 한 번에 약 70초 — clangd 13초, 나머지는 DB(심볼 33.7만 · 참조 214만)를 처음부터 다시 쓰기. 샤드가 하나도 바뀌지 않았으면(새로 쓴 샤드 · 지운 샤드 없음, 모든 샤드가 DB 보다 오래됨) DB 를 다시 쓰지 않고 시각만 올린다(안 올리면 세션 시작 훅이 매번 다시 띄운다) → 같은 상황 8.7초. `--force` 면 다시 쓴다. 시험 test_cindex_lock 6.
- 남은 것: 파일 몇 개만 바뀌어도 DB 는 전체를 다시 쓴다(MNYS 약 55초, 큰 프로젝트는 그 배수). 바뀐 샤드의 파일만 갈아 끼우는 증분 적재는 요약 표(sym_stats · sym_callers · sym_modules)도 다시 계산해야 해서 따로 한다.

## 반영된 것 (누적)

- `evidence.py roots` + 커밋이 적으면 게임 소스가 가장 많은 하위 저장소 안내 (게임 소스 0 인 저장소는 제외)
- SessionStart `game_context.py`: 엔진·소스 저장소·스킬 라우팅 안내
- 그림 규칙 3줄을 SKILL.md 본문으로, 셸 변수 축약 제거
- `ue_q.py`: 첫 조회 때 엔진 인덱스 자동 생성, 엔진 소스가 없는 설치 경고, 프로젝트 엔진 버전과 다르면 경고
- `game-design-doc`, 비대화식 bootstrap
- 하네스 이벤트 로그 + 추적 훅 + 모니터 mod, `cindex.py`(clangd 의미 인덱스), `index_view.py`(웹뷰), game-patterns 도메인 증상·패턴 심화·UE 관용구 (2026-10-06)
- `cindex.py` 속도: RIFF 기본, `--unity N`, `--mode bg` 증분(`cindex_speed.py`) · 웹뷰 계층/트리 그래프·증분 칸·인덱스 해부 (2026-10-06)
- `index_build.bat` / `index_all.py`: 인덱스 한 번에 만들기 (gq → ue_q → clangd, 단계별 결과) (2026-10-06)
- 엔진 폴더 지정: `index_all.py --engine-root`, 못 찾으면 묻기, 프로젝트별 저장을 `ue_q.engine_root()` 가 읽음 (2026-10-06)
- setup 이 clangd 도구 설치: `clangd_tools.py` (23.1.0 고정, SHA-256 대조, 못 찾는 것만, 실패해도 계속) (2026-10-06)
- 웹뷰: 인덱스 파일이 바뀌면 화면을 열 때 다시 읽음 · cindex: Windows 에서 열린 DB 는 backup API 로 덮어쓰기 (2026-10-06)
- 엔진 찾기: HKCU Builds(소스 빌드) · HKLM 64비트 보기 · LauncherInstalled.dat · 엔진 폴더 안 프로젝트, 못 찾으면 본 곳 출력 (2026-10-06)
- `cindex.py cdb`: Win64 에서 `-Compiler=Default` — UBT 가 Clang 구성 요소를 요구하지 않게 (2026-10-06)
- `cindex.py cdb`: UBT 가 실패하면 UHT 를 건너뛰고(`-NoExecCodeGenActions`) 다시 (2026-10-06)
- 웹뷰: clangd 프로젝트+엔진을 한 소스로 (MultiIndex, 개요는 겹친 심볼 한 번만) (2026-10-07)
- "실패 TU" 표시를 "오류 있던 TU" 로 (오류가 있어도 심볼은 대부분 남는다 — 시험) (2026-10-07)
- 그림: mermaid·marked 동봉(설치 불필요) + Stop 훅 `diagram_view.py` 가 답변 속 mermaid 를 HTML 로 열기 (2026-10-07)
- clangd 조회 스키마 2: 파일 소유권 분할 · 요약 표 · 경로 순 keyset 커서 · `optimize` · 에이전트용 `refs` 출력 (2026-10-08)
- compile_commands 의 `@"…rsp"` 따옴표 벗기기(`split_windows`) — 실제 UE 프로젝트 인덱스가 비던 것 · `index_all.py --jobs` (2026-10-14)
- 런처 설치 엔진의 엔진 cdb 합성 `engine_cdb.py` (VS Code 생성기의 모듈 rsp + 엔진 .cpp, 빈 .gen.cpp) (2026-10-14)

- 위키 하네스(jokate-wiki) 연결: 규칙 템플릿 [선택] '위키' 모듈 · game-architecture 5절 4번 확정 단계 · game-design-doc 사양 표를 위키 원자료로 (2026-10-17)

- 훅 범위: `stuck_watch` · `diagram_view` 를 게임 프로젝트에서만 (2026-10-16)

- gq: Library · Temp · Logs · obj · Build 는 루트에서만 뺀다 (2026-10-17)

## 2026-10-23 — 답은 한국어로만 (`rules/common.md`)

사용자: 하네스를 연결하면 답이 영어로 바뀐다. 공용 규칙에 언어 줄이 없었다 — 영어 엔진 소스 · 도구 결과를 많이 읽으면 그쪽으로 기운다.
`## 답변 길이` 를 `## 답변` 으로 합치고 첫 줄에 "한국어로만 쓴다(영어 자료를 읽은 뒤에도)." 를 넣었다(61 B). 늘 들어가는 글 하네스 몫 6,935 → 6,979 B / 7,000 B
(제목 · "답변은 " 을 줄여 17 B 를 되찾았다). 이 PC 는 `install.py --no-tools` 로 전역 CLAUDE.md 구간을 갱신했다. 대화형 세션에서 실제로 덜 기우는지는 아직 안 봤다.

## 2026-10-23 (2) — 뺀 훅 등록이 남아 프롬프트마다 오류 (`install.py`)

다른 PC: `can't open file '...\.claude\hooks\handoff.py'`. 원인: `install_hooks` 는 뺀 훅 파일을 늘 `.removed` 로 치우는데,
settings.json 의 등록을 지우는 `drop_obsolete` 는 `--apply-settings` 일 때만 돌았다 — `install.bat`(그 플래그 없음)으로 업데이트하면
파일만 없어지고 등록이 남는다. 고침: `drop_obsolete_settings` 가 플래그와 상관없이 하네스 등록만 지우고(.bak 남김, 훅 추가는 안 함),
settings.json 을 못 읽으면 뺀 훅 파일을 그대로 둔다. 시험: `test_hook_scope.py` `test_plain_install_also_drops_the_registration`.
그 PC 의 즉시 해결은 지금 main 으로도 `install.bat --apply-settings`.

## 2026-10-27 — Matt Pocock 스킬에서 빌려 오기 (`docs/UPSTREAM.md`)

사용자: mattpocock/skills 와 하네스가 비슷한 듯 다르니, 더 좋게 만들 부분은 빌려 와서 합치자. 그 사람의 업데이트도 계속 받고 싶다.
- **겹침 실측:** 먼저 플러그인(`mattpocock-skills@claude-plugins-official`, 사용자 범위)을 깔고 MNYS 사본에서 겹치는 요청을 돌렸다(Sonnet 15회, $4.9).
  - 하네스 스킬이 먼저 불렸다: game-testing 2/2, game-architecture 4/4, 버그 원인은 wiki-query 2/2.
  - tdd 가 끼어든 것은 '테스트 먼저 버그 수정' 1/2 뿐이다(뒤에 game-testing 이 불렸다).
  - 권한 거부 `Skill(mattpocock-skills:tdd)` 로 스킬 하나만 막을 수 있다.
- **옮긴 것(설명 줄은 그대로, 본문 · 참고 문서만):**
  - game-testing: 테스트 위치를 먼저 정한다, 한 번에 한 조각, 동어반복 금지(기대값은 기획서 예시에서) — `references/good-tests.md`.
  - game-testing: 원인 모를 버그 순서 — `references/debugging.md`. 하네스에 디버깅 안내가 없었다.
  - game-architecture: 과설계 가드에 지우기 시험과 '구현체 하나면 가짜 경계', 질문 쓰는 법에 '사실은 직접 찾는다 · 지금 답할 수 있는 질문만'.
- **업데이트를 놓치지 않게:** 원본 사본(`docs/third_party/mattpocock-skills/`, 1.3.1 · 49dd158)과 대응표(`upstream.json`)를 두었다.
  `tools/upstream_check.py` 가 자동 업데이트되는 설치본과 비교해 다시 볼 곳을 알리고, install.py 끝에도 한 줄 낸다. MIT 전문은 `docs/third_party/`.
- **시험:** `test_upstream_check.py` 5개(플러그인 없음 · CRLF 무시 · 바뀜 → accept · 원본 삭제 · 저장소 대응표). 기존 시험 전부 통과.
  하네스 몫 항상 글은 7,094 B 로 변화 없다(이미 7,000 B 를 넘어 있었다).
- **안 본 것:** 바뀐 본문이 실제 세션에서 테스트 · 질문 모양을 바꾸는지.

## 2026-10-27 (2) — 빌려 오기 2단계 · 추천 붙이기 · 설명 줄 정리

사용자: 적용할 수 있는 부분은 다 적용하자. 추천은 붙이되 고르는 건 나, 설명 줄 다듬기도 이번에 같이.
- **옮긴 것:** prototype · improve-codebase-architecture · code-review · codebase-design(DEEPENING · DESIGN-IT-TWICE) → game-architecture references 4개(`prototype` · `scan` · `interface-design` · `review`).
  domain-modeling → game-design-doc `references/terms.md`. writing-for-agents → `docs/WRITING.md`. 원본 사본 19개 · 대응표는 `docs/UPSTREAM.md`.
- **추천:** 선택지 표 · 질문 표 · 후보 표 · 인터페이스 비교 아래에 `추천: X — 이유`. 5절에서 멈추는 것은 그대로다. 평가 케이스 3개를 `추천\s*[:：]` 확인으로 바꿨다.
- **설명 줄:** 6개 합 3,537 → 2,377 B, 하네스 몫 7,094 → 5,934 B(한도 7,000 B 안으로).
  대조(MNYS 사본, Sonnet, 요청마다 1회): 전 13/14 + 2/2, 뒤 15/15. "프로토타입으로 확인"이 플러그인 prototype → game-architecture 로 돌아왔다. bootstrap 요청 1건은 사용량 한도(429)로 무효. 비용 약 $7.2.
- **정정:** 이 PC 의 `~/.claude/skills/game-*` 는 저장소로 가는 연결 폴더(junction)라, 고친 내용은 install.bat 없이 바로 반영된다.
- **안 본 것:** 1회 대조라 흔들림은 모른다. 새 references 4개가 실제 세션에서 끝까지 따라가지는지.

## 2026-11-03 — AWS AI-DLC 에서 빌려 오기 (`docs/UPSTREAM.md`)

사용자: 친구가 알려 준 awslabs/aidlc-workflows 에서도 키메라 할 부분을 적용해 보자.
- **읽은 것:** main@cc22ef5(v2.11.2 뒤) 를 얕게 받아 세 갈래(흐름 엔진 · 리뷰와 배우는 고리 · Claude Code 연결과 훅)로 읽었다(Sonnet 서브에이전트 셋). 프로토콜 · 안내 글만 읽었고 TS 엔진은 읽지 않았다.
- **옮긴 것(글 규칙만):** review.md 판정 형식 · 임계값 · 고치기 2회, game-testing 실패 사다리(`references/when-it-fails.md`) · 검증 명령 고정 · 못 돌린 검사, game-mcp 두 번 실패하면 멈춤, 구조 스킬 답 읽기 · 계획이 고른 안과 어긋날 때만 멈춤, game-design-doc 어긋나는 출처는 둘 다 인용.
- **사용자 결정:** 작업 크기별 절차 표 안 넣음 · 계획 승인은 어긋날 때만 · 배우는 고리 안 넣음 (추천안 셋 그대로).
- **업데이트 추적:** 깔지 않는다(설치기가 PATH 를 바꿈, 늘 들어가는 글 약 50KB). `upstream_check.py` 에 `kind: git` 원본을 더해 `--remote` 일 때만 GitHub 와 비교한다. 실제 원격 비교: 그대로(cc22ef5).
  네트워크 실패는 "확인 못 함"으로 "그대로"와 구별한다. install.py 요약은 네트워크 없이 그대로다.
- **확인한 것:** 세션 시작 안내는 일반 stdout 이라 원본이 짚은 함정(JSON 최상위 additionalContext 는 버려짐)에 해당하지 않는다. 훅이 돌았는지는 harness_events · 모니터 mod 가 이미 보여서 원본의 하트비트는 옮기지 않았다.
- **시험:** `test_upstream_check.py` 10개(git 원본 5개 추가: 기본은 네트워크 없음 · 줄끝 무시 · 닿지 않음 ≠ 그대로 · 바뀜 → accept · 원본 삭제). 설명 줄은 안 바꿔 대조 시험은 다시 돌리지 않았다.
- **안 본 것:** 새 규칙(실패 사다리 · 판정 임계값 · 답 읽기)이 실제 세션에서 지켜지는지.

## 2026-11-03 (2) — 반대 검토 (`game-architecture/references/critique.md`)

사용자: 주니어라 내 아키텍처 판단도 틀릴 수 있고, AI 제안도 맞는지 비판적으로 볼 장치가 있어야 한다. grill-me 처럼 질문으로 반박을 따지되, 전부 부정으로 흘러 답을 못 내고 빙빙 도는 것은 막아야 한다.
- **언제:** 새 시스템 · 경계 · 데이터 구조를 정할 때, 사용자가 직접 구조를 냈을 때. 사용자 안도 그대로 구현하지 않고 선택지 한 행으로 넣는다.
- **어떻게:** 누가 낸 안인지 · 추천을 모르는 비판자 서브에이전트(기본 Sonnet, "중요"면 Opus)가 안마다 오류 가능성(가정 · 확장 · 경계 · 데이터 · 검증 · 지향)과 질문을 낸다.
- **빙빙 돌지 않게:** 오류 가능성마다 '풀리는 조건'(없으면 버림) · 추정뿐이면 결론을 못 바꿈 · 고를 안을 바꾸는 질문만 · 두 바퀴(3개 · 2개) · 끝은 반드시 '가장 덜 나쁜 안' · 확인할 수 없는 반대는 프로토타입이나 남은 반대로.
- **밀려서 동의 안 하기:** 반박은 새 근거가 있을 때만 판단을 바꾼다. 사용자 근거가 이기면 추천을 거둔다. 풀리지 않은 반대는 결정 기록에 남겨 같은 축 요청 때 맞았는지 본다.
- **render.py:** '반대 검토' 절을 선택지 바로 뒤에 보인다. 그림 절을 찾던 코드가 FRONT 목록의 자리 번호(FRONT[2])에 기대고 있어, 절을 끼우자 그림 끼워 넣기 시험이 깨졌다 → 이름(FIG_HEADS)으로 찾게 고쳤다. 시험 1개 추가.
- **안 본 것:** 실제 세션에서 비판자가 이름을 모른 채 판정하는지, 두 바퀴 안에 끝나는지, 비용(1회 약 $0.3 추정).

## 2026-11-05 — 사람이 읽는 글 규칙 (`docs/READING.md`)

사용자: 하네스가 만드는 문서가 전부 구구절절이다. 설계점만 보게 된다. 장황한 설명보다 확실하게. 근거는 육하원칙으로.
- **규칙:** 맨 앞엔 정한 것 · 정할 것만 · 본문 단정(확신은 표 칸) · 한 문장 한 사실 · 날짜 꼬리표 없음 · 번호는 근거 표에만 · 지어낸 이름 풀기 · 근거는 육하원칙 표. `rules/common.md` 와 game-architecture 읽기 규칙.
- **검사:** `render.py` 읽기 점검에 넷 추가. 첫 화면 몰아 쓴 줄 0 · 날짜 꼬리표 0(문서 전체) · 첫 화면 작업 · 커밋 번호 0 · 구조 문서는 근거 육하원칙 표. 근거 쪽 몰아 쓴 줄은 수만 알린다.
- **기준값 측정:** 사용자가 읽기 어렵다고 한 문서 3개와 지적이 없던 구조 문서 4개(원본 md, 코드 블록 · 표 · 제목 뺀 글줄).

| 문서 | 지적 | 글줄 | 몰아 쓴 줄 | 날짜 꼬리표 | 번호 |
|---|---|---|---|---|---|
| 코드 위키 개요 | 있음 | 21 | 11 | 13 | 7 |
| 코드 위키 의심 모음 | 있음 | 8 | 3 | 62 | 65 |
| 코드 위키 검증 순서 | 있음 | 19 | 7 | 33 | 2 |
| 플레이백 구조 | 없음 | 33 | 1 | 0 | 1 |
| 행동 판정 초안 | 없음 | 41 | 6 | 0 | 0 |
| 규격 개정안 | 없음 | 25 | 8 | 0 | 0 |
| 어빌리티 기록 | 없음 | 23 | 2 | 0 | 0 |

- **해석:** 날짜 꼬리표와 번호는 지적 문서에만 있다. 몰아 쓴 줄은 양쪽에 다 있다 — 지적이 없던 문서도 기준(가운뎃점 3 · 괄호 2)에 걸린다. 사용자는 그 뒤 "전부 길다"고 했으므로 기준을 그대로 둔다.
- **선행 연구:** 길고 목록 많은 답은 훈련 보상의 버릇(Singhal 2023 · Zhang 2024). 가독성 공식과 자기 채점은 못 믿는다(Gruteke Klein 2025 · Panickssery 2024). 한국어 도구는 hanlint · STE-KO 정도. 출처 표는 READING.md.
- **시험:** `test_render.py` 23개(새 3개: 첫 화면만 기준 · 육하원칙 표면 통과 · 날짜 꼬리표 정규식의 오탐 4종).
- **문서 철학 (사용자 인터뷰 두 바퀴):** 독자는 사용자 본인(작업 참고 · 검수, AI 에게도 같은 문서) · 사람과 AI 가 같이 읽는 한 벌 · 결정마다 왜와 근거를 매단다 · 왜는 자세히(문제 · 버린 안 · 대가 · 뒤집는 조건, ADR 칸) · 코드 구조 문서는 자세히 쓰되 결정 단위로. READING.md '문서 철학' · '결정 블록'.
- **연구 반영:** 첫 두 낱말에 핵심(NN/g F 패턴) · 꾸밈말 없이 사실만(Nielsen · Morkes 1997, 객관 +27%) · 소제목은 결론 문장(층 케이크, 근거 약함). 폰 이해도가 낮다는 통념은 NN/g 연구에서 지지되지 않아 폰 규칙은 사용자 선호로만 적었다.
- **검사 추가:** 구조 문서의 추천 밑 왜 네 칸(문제 · 버린 안 · 대가 · 뒤집는 조건). 전역 CLAUDE.md 하네스 절 539 → 1447 B, 하네스 몫 5934 → 6842 B (한도 7000).
- **안 본 것:** 대화 답에는 기계 검사가 없다(전역 규칙만). 새 규칙으로 쓴 문서를 사용자가 실제로 더 잘 읽는지. hanlint 시험(설치 허락 필요).

## 2026-11-05 (2) — agy 플러그인 (`install.py` 의 `install_agy`)

결정: 릴레이의 Gemini 직원이 쓰는 agy(Antigravity CLI)에 규칙과 스킬 4개를 플러그인 하나로 둔다.
- 문제: 문서 시범에서 Gemini 직원은 전역 CLAUDE.md 를 받지 못했다. agy 는 CLAUDE.md 를 읽지 않는다.
- 버린 안: 스킬을 정션으로 잇기 — agy 가 정션 스킬을 읽지 않는다(아래 실측).
- 버린 안: 전역 `~/.gemini/config/skills.json` 에 저장소 경로 등록 — 사용자 파일과 섞이고, Windows 절대 경로가 작업 폴더 기준으로 풀릴 수 있다.
- 대가: 스킬은 복사본이다. 저장소를 고치면 `setup.bat` 을 다시 돌려야 agy 에 들어간다. 홈마다 약 4.4MB 가 든다.
- 뒤집는 조건: agy 가 정션이나 심볼릭 링크 스킬을 읽게 되면 링크로 바꾼다.

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| Claude | 2026-11-05 16:51 | 계정 1 | `agy plugin list` | 스킬을 정션으로 이었을 때 | 플러그인 발견 확인 | "1 rule" 만 보였다 |
| Claude | 2026-11-05, f4b41cd 전 | 계정 1 | `agy plugin list` | 스킬 하나만 복사본으로 바꿨을 때 | 정션이 원인인지 | "1 skill, 1 rule" — 정션이 원인 |
| Claude | 2026-11-05, f4b41cd 전 | 계정 1 · 2 · 3 | `agy plugin list` | 계정 폴더를 홈으로 | 세 계정 모두 | "4 skills, 1 rule", 켜짐 |
| Claude | 2026-11-05, f4b41cd 전 | 계정 1 | `agy -p`, gemini-3.8-flash-low | 규칙 '## agy 에서 쓸 때' 둘째 항목을 옮기고 game- 스킬을 대게 | 규칙과 스킬이 대화에 실리는지 | 스킬 4개를 댔다. 화면 출력이 깨져 글자 대조는 못 했다 |
| Claude | 2026-11-05, 877f474 전 | 계정 2 | `agy -p`, gemini-3.8-flash-low | 같은 질문, 표준 출력 바이트를 UTF-8 로 풀어 대조 | 글자 대조 | 둘째 항목과 글자까지 같다 |
| Claude | 2026-11-05, f4b41cd 전 | 계정 1 · 2 · 3 | `hooks.json`, `mcp_config.json` 수정 시각 | 설치 전후 비교 | 릴레이 가드 파일을 안 건드렸는지 | 10-30 그대로 |

- **지킨 것:** 플러그인에 `hooks.json` 과 `mcp_config.json` 을 두지 않는다. 릴레이 가드는 계정의 hooks.json 하나로 판정한다. 플러그인 훅은 그 옆에서 따로 돈다. 시험이 이것을 막는다.
- **뺀 스킬:** game-bootstrap 은 Claude Code 의 훅과 settings.json 을 깐다. game-mcp 는 Claude Code 훅(mcp_guard)을 전제로 한다.
- **agy 몫 규칙:** `rules/agy.md` 를 공용 규칙 뒤에 붙인다. 지금은 세 줄이다. 저장소 맨 위의 CLAUDE.md 를 먼저 읽는다. Claude Code 전용 기능은 건너뛰고 보고에 적는다.
- **시험:** `test_install_agy.py` 12개.
- **안 본 것:** 릴레이를 거친 실제 직원 런에서 규칙을 지키는지. 스킬이 제때 불리는지.

## 2026-11-05 (3) — 코드 모양 규칙 (`rules/common.md` 의 '코드 (C++ · C#)')

결정: 새로 쓰거나 고치는 C++ · C# 함수는 첫머리 검사 후 바로 반환하고, 모든 `if` 에 중괄호를 붙인다.
- 문제: 조건이 늘면 중첩이 깊어지고, 어느 검사에서 막혔는지 읽기 어렵다.
- 버린 안: 프로젝트 지침의 "제어문 다음 줄 한 줄짜리 허용" — 사용자가 이 규칙을 우선으로 정했다.
- 대가: 전역 CLAUDE.md 하네스 절이 1447 → 3198 B 로 늘었다. 하네스 몫은 3824 → 5575 B 다 (한도 7000).
- 뒤집는 조건: 하네스 몫이 한도에 닿으면 예시 코드를 스킬 참고 문서로 옮긴다.

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| 사용자 | 2026-11-05 | 대화 | 규칙 원문과 예시 | 붙여 넣기 | 가독성 | 원문 |
| Claude | 2026-11-05, 184e7bc 전 | 전역 CLAUDE.md, agy 홈 4곳 | '## 코드 (C++' 절 | 문자열 검색 | 들어갔는지 | 모두 들어갔다 |
| Claude | 2026-11-05, 184e7bc 전 | `tools/context_budget.py` | 하네스 몫 | 측정 | 한도 | 5575 / 7000 B |

## 2026-11-05 (4) — 추천 · 결정 블록 · '언제' 칸 검사 (`render.py` 읽기 점검)

결정: 선택지를 내면 추천을 쓴다. 읽기 점검이 이름을 바꾼 절과 결정 블록도 본다.
- 문제: 문서 시범 1차에서 스나이퍼가 '선택지'를 GUIDE 양식의 '고를 것'으로 바꾸고 추천을 지웠다. 검사가 구조 문서로 보지 않아 통과했다.
- 문제: 2차 문서는 `### 결정:` 블록만 썼다. 블록 안의 왜 칸은 검사하지 않았다. '언제' 칸에는 "구조 검토 시점"이 들어갔다.
- 버린 안: '언제' 칸에 숫자를 강제 — 코드 사실의 '언제'는 "공격이 맞을 때"처럼 불리는 때다.
- 대가: GUIDE 양식대로 추천을 지운 문서는 이제 읽기 점검에서 넘는다. POLICY · GUIDE 를 맞추기 전까지 직원 문서가 걸린다.
- 뒤집는 조건: 검토, 작성, 문서, 조사 낱말이 코드 사실의 '언제'에서 자주 걸리면 낱말을 줄인다.

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| 사용자 | 2026-11-05 | 대화 | 추천을 쓴다 | 결정 | GUIDE 의 "추천은 쓰지 않는다"와 갈림 | 원문 |
| Claude | 2026-11-05, 80de7f8 뒤 | 스나이퍼 1차 문서 | 새 검사 | `render.check` | 전에 통과했던 것 | 추천 없음으로 넘는다 |
| Claude | 2026-11-05, 80de7f8 뒤 | 스나이퍼 2차 문서 | 새 검사 | `render.check` | 손으로 본 문제를 잡나 | 결정 블록 6개 중 1개 칸 빔, '언제' 5줄 |
| Claude | 2026-11-05, 80de7f8 뒤 | 2차 문서의 빈 블록 | 어느 칸 | 칸 이름 대조 | 오탐인지 | 미결정 블록. 대안만 있고 버린 안 · 대가 · 뒤집는 조건이 없다 |

- **시험:** `test_render.py` 27개. 새 4개는 고를 것 절, '언제' 칸, 첫 화면 근거 표의 번호, 결정 블록이다.
- **함께 고친 것:** 이 파일의 근거 표 '언제' 칸을 날짜와 커밋으로 바꿨다.

## 2026-11-10 — 모델 세대 재점검: 유지 · 바꿈 · 버림 (`docs/experience/model-generation-recheck.md`)

사용자 요청: 모델이 많이 올랐으니 하네스에서 필요한 것과 아닌 것을 가르고, 지금의 하네스 흐름을 다시 조사해 고친다.

| 분류 | 요소 | 근거 한 줄 |
|---|---|---|
| 유지 | 조회 스크립트 (엔진 소스 조회 · 의미 인덱스 · 문서 렌더 · 변경 이력) | 13일에 엔진 조회 393회 · 인덱스 73회. 모델이 저장소만 봐서는 못 얻는다 |
| 유지 | MCP 가드 | MCP 호출 3084회에 가드 93회. 예외 없는 함정 지식이다 |
| 유지 | 전역 답변 · 문서 규칙, 읽기 점검, agy 플러그인 | 사용자 고유 선호다. 전역 절이 공식 권고(200줄) 안이다 |
| 유지 | 스킬 6개 본문, 사용 기록(이벤트 로그) | 본문은 부를 때만 든다. 기록은 이 점검의 근거였다 |
| 바꿈 | 세션 시작 안내 | "요청 → 스킬" 지시를 빼고 그 프로젝트의 위키 · 인덱스 명령만 사실로. 1644 → 869 B |
| 바꿈 | game-architecture 설명 | 사용자가 구조를 직접 낸 요청을 한 구절로 넣었다. 587 → 675 B |
| 바꿈 | C++ · C# 코드 규칙 | 전역 CLAUDE.md 에서 경로 조건부 규칙 파일로. 그 파일을 다룰 때만 실린다 |
| 버림 | 매몰 경고 훅 (stuck_watch) | 경고 10건 뒤에 모델이 모두 그대로 이어 갔다. 편집 · 셸 호출마다 동기로 돌았다 |
| 버림 | 세션마다 뜨던 "MCP 가드 후보 N종" 줄 | 50건이 쌓이도록 검토 0회. game-mcp 스킬이 같은 내용을 다룬다 |

결정: 세션 안내에서 지시를 빼고 사실만 남긴다.
- 문제: 세션마다 "요청을 받으면 스킬을 먼저 부른다"가 들어가는데 스킬은 298세션에 17회 불렸다. 스킬 설명과 같은 일을 두 번 했다.
- 버린 안: 안내를 통째로 빼기 — 인덱스 명령 경로는 모델이 알 길이 없다. 2026-10-22 대조에서 명령 줄을 줄이자 인덱스 사용이 반으로 줄었다.
- 대가: 사용자가 구조를 직접 낸 요청에서 스킬 호출이 0/4 로 떨어졌다. 설명 한 구절로 4/4 로 되돌렸다.
- 뒤집는 조건: 다른 요청 꼴에서 스킬이 안 불리는 사례가 쌓이면 설명을 먼저 고치고, 그래도 안 되면 안내 줄을 되살린다.

결정: 매몰 경고 훅을 뺀다.
- 문제: 정상 구현 중에 "같은 파일 5회 수정" 경고가 떴다. 모델은 무시하거나 "예상한 수정"이라 답했다.
- 버린 안: 셸 연속 실패 신호만 남기기 — 13일에 1회 떴고 그때도 모델이 그대로 이어 갔다.
- 대가: 실제 매몰을 알려 줄 기계 신호가 없다. 사람이 본다.
- 뒤집는 조건: 같은 접근을 되풀이하다 끝난 세션이 실제로 보고되면 그 사례로 신호를 다시 만든다.

결정: 코드 규칙을 경로 조건부 규칙으로 옮긴다.
- 문제: MNYS 에서 하네스 몫 항상 글이 9020 B 였다. 한도는 7000 B 다. 코드 규칙 1.7 KB 가 코드를 안 만지는 세션에도 들어갔다.
- 버린 안: 한도를 올리기 — 한도의 근거(항상 글이 가장 비싸다)가 그대로다.
- 대가: 새 파일은 규칙이 실리기 전에 첫 줄이 쓰일 수 있다. 전역 절에 "새 파일 전에 같은 폴더 소스를 먼저 읽는다" 한 줄을 뒀다.
- 뒤집는 조건: 규칙을 어긴 새 파일이 보고되면 전역 절로 되돌린다.

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| Claude | 2026-11-10 | 이벤트 로그 3391줄, MNYS 대화 기록 298개 | 요소별 동작 횟수 | 집계 스크립트 | 무엇이 쓰이나 | 확인 |
| Claude | 2026-11-10 | MNYS, Sonnet, 첫 6턴 | 스킬 호출 | 요청 5종, 두 팔 | 안내 줄을 빼도 되나 | 지금 11/11 · 뺀 팔 7/11, 설명 추가 뒤 두 팔 4/4 |
| Claude | 2026-11-10 | MNYS, Sonnet, 첫 8턴 | 인덱스 사용 | 조회 요청 4종, 팔마다 10회 | 문구를 바꿔도 되나 | cindex 23 대 26 · Grep 18 대 20 |
| Claude | 2026-11-10 | 임시 폴더, Sonnet | 경로 조건부 코드 규칙 | 고치기 · 새 파일, 릴레이 옵션 유무 | 규칙이 실리나 | 4/4 |
| Claude | 2026-11-10 | 임시 폴더, Haiku | 경로 조건부 규칙의 범위 | 암호 한 줄 규칙, 읽기 · 새 파일 · 무관한 질문 | 맞는 파일에서만 실리나 | 읽기 · 새 파일에서 실리고 무관한 질문에서는 안 실렸다 |
| Claude | 2026-11-10 | `tools/context_budget.py` MNYS | 하네스 몫 | 측정 | 한도 | 9020 → 6614 B (한도 7000) |
| Sonnet 조사 에이전트 | 2026-11-10 | Anthropic 공식 문서 8건, 논문 1건 | 하네스 흐름 | 웹 조사 | 바깥 기준 | 중간. 요약을 받았고 원문 대조는 안 했다 |

- **하지 않은 것:** 플러그인 묶음으로 바꾸기(플러그인은 전역 규칙을 못 주고 스킬 이름이 바뀐다). 공식 LSP 로 인덱스 바꾸기(UE5 규모 미검증). 스킬 본문 줄이기(스킬 없는 기준선 대조가 먼저다). 사용자 프로필 문서 새로 만들기(권하는 근거를 못 찾았다. 전역 규칙의 이유 줄과 READING '문서 철학'이 그 일을 한다).
- **다음에 볼 것:** game-design-doc 은 13일 0회다. 15일 규칙에 닿으면 뺀다. MNYS 의 가드 후보 50건은 프로젝트 쪽 검토가 필요하다.
- **시험:** 102개(game-architecture 27 · game-bootstrap 50 · game-onboard 25). 새 것: 코드 규칙 설치 5, 수동 스킬 설명 제외 1, stuck_watch 등록 지우기 1.
- **안 본 것:** Opus · Fable 에서의 같은 대조. 답의 품질. 릴레이를 거친 실제 직원 런.

## 2026-11-15 — 공식 LSP 도구로 자체 인덱스를 바꿀 수 있나: 유지

결정: 자체 인덱스(cindex)를 유지한다.
- 문제: Claude Code 의 LSP 도구는 MNYS 에서 참조 찾기가 5번 중 5번 빈 답이었다. MNYS 루트의 `.gitignore` 가 `Source/` 를 무시하고(소스가 중첩 저장소다), LSP 도구가 무시된 파일의 결과를 걸러 낸다.
- 버린 안: LSP 로 바꾸기 — 소스가 중첩 저장소인 프로젝트에서 참조를 못 준다. 파생 타입 조회가 없어 모델이 grep 으로 갔다. 엔진 인덱스도 없다.
- 대가: 색인 만들기와 조회 스크립트를 계속 우리가 돌본다.
- 뒤집는 조건: LSP 도구가 무시 규칙으로 결과를 거르지 않게 되고 타입 계층 조회가 생기면 다시 본다. 소스가 루트 저장소에 있는 프로젝트에서는 보조로 쓸 수 있다.

결정: `cindex.py refs --files` 를 넣는다.
- 문제: "어느 파일이 쓰나" 과제에서 줄 목록을 커서로 넘기다가 두 번 다 rg 로 빠졌다.
- 버린 안: 줄 목록의 한도를 올리기 — 4 KB 한도의 근거(요약한 검색이 낫다)가 그대로다.
- 대가: 옵션이 하나 늘었다. 안내는 잘림 줄에만 붙였다.
- 뒤집는 조건: 15일 동안 0회면 뺀다.

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| Claude | 2026-11-10 | MNYS, Sonnet, 과제 4종 × 2회 | cindex 팔과 LSP 팔 | LSP 팔은 cindex 를 막고 clangd 플러그인을 `--plugin-dir` 로 | 바꿀 수 있나 | 재현율 같음 · 평균 30초 대 37초 · 3.5턴 대 4.8턴 · $1.97 대 $1.72 |
| Claude | 2026-11-10 | 같은 실행 | LSP 팔의 도구 사용 | 기록 집계 | LSP 가 실제로 쓰였나 | 호출자 2/2 성공 · 참조 5/5 빈 답 · 파생과 파일 목록은 LSP 를 안 쓰고 grep |
| Claude | 2026-11-10 | `MNYS/Source` 를 작업 폴더로 | 같은 참조 찾기 한 번 | 무시 규칙이 없는 폴더에서 | 빈 답의 원인 | 6건이 나옴 — 원인 확인 |
| Claude | 2026-11-10 | clangd 에 LSP 로 직접 | 참조 · 호출자 · 파생 | 같은 색인 샤드 사본 | 엔진 수준 차이 | cindex 와 같은 답 · 첫 답 13초 |
| Claude | 2026-11-10 | MNYS, Sonnet, 파일 목록 과제 2회 | `--files` 넣기 전과 뒤 | 같은 과제 | 줄었나 | 7~8턴 → 4턴 · $0.27~0.30 → $0.21~0.22 · 두 번 다 `--files` 사용 |

- **안 본 것:** 공식 플러그인을 원본 설정 그대로 깔아 처음부터 색인하는 경우. C# LSP. Opus · Fable.

## 2026-11-15 — 프로젝트의 컨벤션에 맞추기: 선례 · 팀 피드백 장부 · 납득 검사

결정: 구조 조사의 기준점을 사용자에서 프로젝트로 옮긴다.
- 문제: 사용자가 회사에서 낸 데이터 구조가 동료 검토에서 좋은 방법이 아니라는 지적을 받았다. 하네스의 전역 규칙과 대화가 사용자 시각으로 차 있고, 모델은 사용자의 전제에 동조한다. 구조가 납득되는지는 다른 프로그래머와 기획자의 방식이 정한다.
- 버린 안: 전역 규칙을 더 정교하게 쓰기 — 원인을 키운다. 저장소를 훑어 컨벤션 문서를 자동으로 쓰기 — 자동 생성 안내 파일은 성공률을 낮추고 비용을 올린다(arXiv 2602.11988).
- 대가: 구조 조사마다 선례 조회가 한 번 든다. 장부는 사용자가 말해 줘야 쌓인다. 스킬 설명이 한 구절 늘었다.
- 뒤집는 조건: 혼자 하는 프로젝트에서는 선례가 전부 사용자 것이라 첫 장치가 뜻이 없다. 도구가 그렇게 알리고 장부만 쓴다.

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| `evidence.py precedent` | 구조를 내기 전 | 소스 저장소(git · svn) | 같은 종류를 넣은 커밋 · 넣은 사람 · 같이 바뀐 곳 | 추가 표시(git `--diff-filter=A`, svn `action="A"`)로 | 팀이 넣는 꼴을 기준으로 삼으려고 | git 확인 · svn 은 로그 해석만 확인 |
| 사용자 | 동료에게 지적받았을 때 | `<프로젝트>/.claude/team_feedback.md` | 상황 · 낸 것 · 팀이 고른 것 · 이유 | 말로 알리면 스킬이 덧붙인다 | svn 에는 검토 기록이 없다 | 형식만 정함 |
| `game_context.py` | 세션 시작 | 세션 안내 | 장부가 있으면 한 줄 | 항목 수를 센다 | 스킬이 읽게 | 확인(시험) |
| 비판자 | 반대 검토 | critique.md 3절 | '납득' 항목 | 선례와 장부를 넘겨받아 | 팀이 받아들일 꼴인가 | 문구만 |

결정: 코드 모양 규칙은 같이 쓰는 저장소에서 프로젝트의 컨벤션과 기존 모양 뒤로 간다.
- 문제: 규칙 첫 줄이 "프로젝트 지침보다 이것이 우선"이었다. 팀 저장소에서 사용자 개인 모양으로 쓰면 위와 같은 원인의 문제가 된다.
- 버린 안: 규칙을 통째로 프로젝트 뒤에 두기 — 혼자 하는 프로젝트에서는 사용자가 정한 모양이 프로젝트 지침보다 우선이라는 앞 결정이 깨진다.
- 대가: 같이 쓰는 저장소인지 모를 때 이력을 한 번 본다.
- 뒤집는 조건: 팀 저장소에서 개인 모양으로 쓴 사례가 보고되면 판별 방법을 고친다.

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| Claude | 2026-11-15 | 임시 git 저장소 둘, Sonnet | 함수 추가 요청 한 번씩 | 커밋한 사람이 남 둘인 저장소와 나뿐인 저장소, 기존 코드는 `!IsValid` 한 줄짜리 | 규칙이 갈리나 | 팀: `if (!IsValid(Target)) return;` · 혼자: `IsValid(Target) == false` 와 중괄호 — 1/1 · 1/1 |

- **근거 글:** 검토 지적을 규칙으로 쌓는 방식(Every, 복리 엔지니어링 — 만든 회사의 자기 보고). 항목을 덧붙이고 요약하지 않기(arXiv 2510.04618). 모델의 동조(arXiv 2510.03667, 2601.08045).
- **안 본 것:** 팀 저장소에서의 실제 효과. svn 작업 사본에서의 실행. 장부가 수십 건으로 커졌을 때.

## 2026-11-15 — 구조 조사 스킬 본문이 지금도 필요한가: 스킬은 필요, 본문 길이는 미결

결정: 스킬은 남긴다. 본문을 줄일지는 사용자가 정한다.
- 문제: 본문이 21 KB 다. 모델이 좋아졌으니 본문 없이도 같은 일을 하는지, 짧은 본문으로 충분한지 몰랐다.
- 버린 안: 스킬을 빼기 — 스킬 없는 팔은 변경 이력을 0/6 회 봤고 기준 합이 26/48 로 가장 낮았다.
- 대가: 이번 대조는 읽기 전용 세션이다. 본문의 절반을 차지하는 저장 · 렌더 · 읽기 규칙은 재지 못했다.
- 뒤집는 조건: 쓰기가 되는 세션에서 짧은 본문이 문서 품질(읽기 점검)까지 같으면 본문을 줄인다.

| 팔 | 기준 합(48) | 종합(5점) | 변경 이력 봄 | 그림 | 반대 검토 | 회당 비용 |
|---|---|---|---|---|---|---|
| 스킬 없음 | 26 | 2.17 | 0/6 | 0/6 | 0/6 | $0.25 |
| 본문 그대로(21 KB) | 40 | 3.33 | 5/6 | 0/6 | 2/6 | $0.37 |
| 일곱 줄을 스킬 본문으로 | 41 | 3.67 | 6/6 | 6/6 | 3/6 | $0.36 |
| 일곱 줄을 시스템 프롬프트로 | 44 | 4.00 | 6/6 | 5/6 | 5/6 | $0.41 |

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| Claude | 2026-11-10 ~ 11-15 | MNYS, Sonnet, 읽기 전용, 사례 2개 × 3회 | 네 팔의 최종 답 24개 | 스킬 거부 규칙 · `--append-system-prompt-file` · `--add-dir` 의 요약 스킬 | 본문이 필요한가 | 표와 같음 |
| Sonnet 채점자 | 2026-11-15 | 최종 답 24개 | 기준 8개와 종합 점수 | 팔 이름을 가리고 답마다 한 번 | 품질 비교 | 채점자 한 명 · 한 번이라 중간 |

- **읽는 법:** 본문 그대로인 팔은 그림을 한 번도 내지 않았다. 본문이 "그림은 파일로 저장하고 대화에는 붙이지 않는다"고 하는데 세션이 읽기 전용이라 생략했다. 짧은 본문은 그 갈래가 없어 대화에 그림을 냈다.
- **안 본 것:** 쓰기가 되는 세션의 문서 저장 · 렌더 · 읽기 점검. 고른 뒤의 5단계(계획 · 구현 · 리뷰). Opus · Fable. 요약본은 시험 당시의 설명과 일곱 줄(`scratchpad/skill_trial/slim.md`)이다.

## 2026-11-19 — 문서 스킬을 여러 개로 뺄까: 넷 도입, 둘 보류

결정: 고르기 양식 · 결정 모음 · 결정 기각 · 변경 설명을 사용자가 부르는 스킬 넷으로 넣는다. 아키텍처 문서와 코드 흐름 문서는 넣지 않는다.
- 문제: 문서가 대충 나온다는 지적이 있었다. 고른 것과 기각한 것이 대화에만 남아 다음 세션이 모른다.
- 버린 안: 여섯 개 전부 — 아키텍처 문서는 `game-architecture` · 위키와 겹치고, 모델이 쓴 구조 문서는 틀림 · 낡음 사례가 많다.
- 버린 안: 스킬 하나에 모드 넷 — 사용자가 부르는 스킬은 설명이 목록에 실리지 않아 나눠도 늘 드는 비용이 0 이다.
- 버린 안: 아티팩트 · 클립보드만 — 회사 PC 는 오프라인 · 기밀 코드다. 로컬 서버가 답을 세션으로 바로 돌려준다.
- 대가: 스킬 폴더가 넷 늘었다. 양식은 로컬 포트를 연다(127.0.0.1 · 주소의 토큰 없이는 읽기 · 쓰기 거절).
- 뒤집는 조건: 15일 동안 한 번도 안 불린 스킬은 뺀다(`harness_trace` 가 `skill.<이름>` · `script.decide.*` 를 남긴다).

| 요청한 것 | 판정 | 넣은 곳 | 근거 한 줄 |
|---|---|---|---|
| `/diff-proto` 변경 설명 | 도입 | `skills/diff-proto` · `selection/scripts/diffdoc.py` | 리뷰 도구들이 diff 를 뜻 묶음 · 위험 순으로 다시 놓는다. 코드는 실제 diff 에서만 온다 |
| `/architecture` 아키텍처 문서 | 보류 | — | `game-architecture` · 위키와 겹친다. 생성 구조 문서의 정확도 64~69%, 낡음 사례 |
| `/code-flow` 코드 흐름 문서 | 보류 | — | 모델이 그린 호출 그래프는 간선을 빠뜨리고 지어낸다. 인덱스(cindex)에서 뽑는 꼴로만 의미가 있다 |
| `/selection` 고르기 양식 | 도입 | `skills/selection` · `scripts/decide.py` · `page.html` | 선택지 카드 + 내보내기가 있는 HTML, 질문 5개 이하 · 추천 붙이기, 답을 파일에 남기기 |
| `/collect-decision` 결정 모음 | 도입 | `skills/collect-decision` · 장부 `.claude/decisions.jsonl` | 결정 맥락을 대화 밖 문서에 둔다. 에이전트는 가리켜 줘야 읽는다 |
| `/reject-decision` 결정 기각 | 도입 | `skills/reject-decision` | 받아들인 기록은 고치지 않고 새 기록으로 뒤집는다. 뒤집힌 것은 유효 목록에서 뺀다 |

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| Claude Code 공식 문서 | 2026-11-19 확인 | code.claude.com/docs/en/skills | 사용자만 부르는 스킬 | `disable-model-invocation: true` 면 설명이 컨텍스트에 안 실린다 | 여러 개로 빼도 늘 드는 비용이 없다 | 확인 |
| `context_budget.py` | 2026-11-19 | MNYS | 하네스 몫 | 6719 B 그대로 · 새 스킬 넷은 0 B | 위를 이 저장소에서 확인 | 확인 |
| Anthropic skill-creator | 2026-11-19 확인 | 설치된 플러그인의 `eval-viewer/generate_review.py` | 리뷰 페이지의 피드백 | 표준 라이브러리 서버가 `feedback.json` 에 저장, 다음 차례가 읽는다 | 같은 꼴의 선례 | 확인 |
| Thariq Shihipar(Anthropic) | 2026-05-20 글 | claude.dev 블로그 | HTML 출력 | 선택지 카드 · 심각도 붙은 diff · 편집기에는 내보내기 버튼 | 문서를 읽게 만든다는 주장. 측정값 없음 | 의견 |
| GitHub spec-kit | 2026-11-19 확인 | `templates/commands/clarify.md` | 확인 질문 | 5개 이하 · 추천 붙임 · 답을 spec 파일에 적는다 | 질문 수 상한과 답 저장의 선례 | 확인 |
| Codeminer42 | 2026-10-16 글 | 블로그 | 결정 기록 | 병합 뒤 고치지 않는다. 새 기록이 옛 기록을 뒤집는다. 뒤집힌 것은 에이전트용 목록에서 뺀다 | 낡은 기록이 에이전트의 지시가 된다 | 한 프로젝트 감사 |
| CodeRabbit · Cognition | 2026-05-13 글 등 | 제품 글 | 변경 설명 | 파일 순서 대신 뜻 묶음 · 층, 지적에 심각도 색 | 리뷰 부담. 효과를 잰 독립 측정은 없다 | 판매사 글 |
| arXiv 2607.01904 | 2026-07 | 한 회사 802명 · PR 196,212건 | 리뷰 부하 | AI 도입 뒤 리뷰어당 부하 약 2배 | 변경 설명이 겨냥하는 문제 | 측정(무작위 아님) |
| arXiv 2510.24428 · The Register | 2025-10 · 2025-11-17 | CodeWikiBench · 보도 | 생성 구조 문서 | 정확도 64.06% · 68.79%, 없는 지원을 있다고 쓴 사례 | 아키텍처 문서 보류 | 측정(제안자 평가) · 일화 |
| arXiv 2505.12118 | 2025 | 논문 | 모델이 만든 호출 그래프 | 직접 호출을 빠뜨리고 없는 간선을 만든다 | 코드 흐름 문서 보류 | 측정(요약만 봄) |
| Claude | 2026-11-19 | `skills/selection/tests` · 브라우저 | 양식 세 종류 | 단위 시험 16개 · 채우기 → Enter → 답 출력 → 탭 닫힘 → 파일 지워짐 한 바퀴씩 | 동작 확인 | 확인 |
| Claude | 2026-11-19 | 이 PC 의 Edge | 새 탭의 `window.close()` | 닫힌 뒤 `/alive` 요청 0회 | Enter 뒤 탭이 닫히는가 | 확인 |

- **항목별 기각:** 고르기 양식은 안마다, 변경 설명은 묶음마다 기각과 이유를 받는다. 이유가 비면 보내지지 않는다. 한 번에 다 받아들이는 버튼은 두지 않는다(사용자 결정 2026-11-19). 고른 안 없이 기각만 온 질문은 선택지를 다시 낸다.
- **장부는 표시한 것만:** 고른 것을 전부 적지 않는다. 양식에서 '장부에 남긴다' 를 표시한 결정만 적는다(사용자 결정 2026-11-19). 전부 적으면 함수 이름 같은 선택이 쌓여 읽지 않는 목록이 된다. 15일 동안 장부를 다시 읽지 않았으면 장부 스킬 둘을 뺀다.
- **추세와 어긋나는 점:** 자체 로컬 서버는 표준 경로(내장 질문 도구 · MCP 입력 요청)가 아니다. 장부는 커밋하지 않아 팀이 같이 보지 못한다. 변경 설명은 짠 쪽이 쓴다. 코드 위키 생성 흐름은 따르지 않았다.
- **안 본 것:** 회사 PC(svn · 다른 브라우저 · 원격 세션). Firefox 는 스스로 닫지 못할 수 있다 — 그때는 "닫아도 된다" 문구가 남는다. 스킬 넷을 실제 작업에 쓴 결과. 변경 설명이 검토 시간을 줄이는지.
- **조사 범위:** 웹 검색 세 갈래(스킬 쪼개기 · 결정 기록과 고르기 양식 · 문서 생성). 공식 문서 · Thariq 글 · spec-kit · Codeminer42 는 직접 열었다. 논문과 제품 글은 조사 에이전트가 열었다. 요약만 본 출처는 '요약만 봄' 으로 적었다.
- **다르게 한 것:** Codeminer42 는 뒤집힌 기록을 에이전트용 목록에서 아예 뺀다. 여기서는 기본 목록(`list`)에서만 빼고 구조 조사는 `list --all` 로 기각 이유까지 읽는다. 기각한 안을 다시 추천하지 않으려면 이유가 필요하다.

## 2026-11-19 (2) — 문서 스킬을 훅으로 띄운다 (`doc_nudge.py`)

결정: 답에 선택지가 나오면 Stop 훅이 고르기 양식을 띄우게 한다. 프롬프트의 낱말이 문서 스킬의 일이면 UserPromptSubmit 훅이 그 스킬 파일을 가리킨다.
- 문제: 넷 다 사용자만 부르는 스킬이라 슬래시 이름을 외워 쳐야 했다. 설명에 적은 말("바뀐 부분 보여줘")은 모델에 실리지 않아 걸리지 않았다.
- 버린 안: 구조 조사 스킬 본문에서 잇기(앞 추천) — 사용자가 훅을 골랐다(2026-11-19). 잇는 방식은 발동률 측정이 없고 구조 조사 밖에서는 안 뜬다.
- 버린 안: 넷의 모델 호출 켜기 — 설명 1,219 B 가 늘 실린다(여유 281 B). 설명만으로는 6~55% 만 불렸다.
- 버린 안: 훅이 스킬 파일을 읽으라고 시키기(첫 꼴) — 한 번 걸릴 때 모델이 다섯 차례 더 돌았다. 양식 꼴과 명령을 훅 글에 넣어 두 차례로 줄였다.
- 대가: 프롬프트마다 · 답마다 파이썬 프로세스가 한 번 뜬다(토큰 0). 걸리면 모델이 두 차례 더 돈다. 선택지 꼴을 정규식으로 잡아 놓치거나 잘못 잡을 수 있다.
- 뒤집는 조건: 15일 기록에서 `doc.nudge.selection` 뒤에 보낸 양식(`script.decide.form` 성공)이 따르지 않으면 뺀다. 잘못 뜬다는 지적이 두 번 오면 Stop 쪽을 끈다.

| 실행 | 모델 차례 | 캐시 쓰기 | 캐시 읽기 | 출력 |
|---|---|---|---|---|
| 훅 없음 | 1 | 17,623 | 33,374 | 574 |
| 훅 · 스킬 파일을 읽게 한 첫 꼴 | 6 | 47,015 | 371,370 | 3,473 |
| 훅 · 명령 하나로 끝나는 지금 꼴 | 3 | 43,449 | 137,849 | 2,231 |

Haiku 4.5 · `claude -p` · 대화가 거의 빈 세션에서 한 번씩 쟀다. 첫 꼴은 `.claude/decide/` 쓰기가 거절돼 양식을 못 띄웠다. 지금 꼴의 셋째 차례 캐시 쓰기 23,345 는 원인을 못 찾았다(대화에 새로 실린 글은 2,000자 안팎이다).

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| Claude Code 2.1.314 | 답이 끝날 때 | 임시 폴더의 프로젝트 설정 훅 + `claude -p` | Stop 훅 입력 | `last_assistant_message` · `stop_hook_active` · `background_tasks` · `permission_mode` 가 온다 | 훅이 방금 답의 글을 읽을 수 있다 | 확인 |
| 같음 | 답이 끝날 때 | 같음 | Stop 훅 출력 | `{"decision":"block","reason":…}` 이면 모델이 한 번 더 돈다. 그 차례의 Stop 은 `stop_hook_active: true` | 양식을 띄우게 시키고 되풀이를 막는다 | 확인 |
| 같음 | 프롬프트를 보낼 때 | 같음 | UserPromptSubmit 훅 | `prompt` 가 오고 `additionalContext` 가 모델에 실린다 | 낱말로 스킬 파일을 가리킨다 | 확인 |
| 같음 | 훅이 뜰 때 | 프로세스 환경 | `CLAUDE_CODE_SESSION_ATTENDED` | `claude -p` 의 훅 프로세스에서 0. 데스크톱 앱 세션은 셸 도구 환경에서 1 을 봤다 | 무인 실행에서 양식이 뜨지 않게 가른다 | 무인 0 은 확인. 사람이 보는 세션의 훅 프로세스 · 터미널 대화형 · IDE · 릴레이 직원 실행은 안 봄 |
| Claude | 2026-11-19 | 이 PC 의 대화 기록 45일치 | 훅의 선택지 판정 | 끝 답 2,639개 중 7개가 걸린다. 줄 머리 `추천:` 이 있는 답은 28개 — 7개는 이름 붙은 선택지(걸림), 21개는 추천 하나뿐. 다른 이름(1안 · 옵션 1)을 써서 놓친 답 0개 | 얼마나 자주 뜨는가 · 실제 답의 꼴과 맞는가 | 확인(이 PC · 구조 조사 차례는 12개 중 2개) |
| Haiku 4.5 | 2026-11-19 | 가짜 UE 폴더 | 선택지 표 + `추천:` 답 | 훅 → `decide.py form -` 백그라운드 → "고르기 양식을 띄웠다" 까지 12초 | 사슬이 이어지는가 | 확인(무인 실행 · 지금 꼴 2번) |
| Haiku 4.5 | 2026-11-19 | 같음 | "지금까지 결정한 것 모아줘" | 훅 안내 → `collect-decision/SKILL.md` 읽기 → `decide.py list` · `collect` | 사용자 전용 스킬도 파일 읽기로 이어진다 | 확인(1번) |
| Claude Code 2.1.314 | 양식 파일을 쓸 때 | 가짜 UE 폴더 | `<프로젝트>/.claude/decide/` 쓰기 | acceptEdits 에서도 민감 경로로 거절 | 양식을 표준 입력(`form -`)으로 받게 했다 | 확인 |
| Codeminer42 · Spence | 2026-04 · 2025-11 · 2026-02 글 | 블로그 측정 | 스킬이 불리는 비율 | 설명만 6~55% · 훅 주입 66~100% · 안내 한 줄 29~33% | 훅을 고른 근거 | 표본 15~50 · 한 저자씩 |
| 하네스 앞선 실측 | 2026-10 | GUIDE 4절 | 훅이 넣은 안내 | 스킬 호출을 올리지 못했다 | 이번 훅은 스킬 호출이 아니라 파일 읽기 · 명령 실행을 시킨다. Stop 쪽은 안내가 아니라 이어 가기다 | 다른 조건 |

- **잡는 꼴:** 줄 머리의 선택지 이름(`| A. … |` · `- B안:` · `### C)`)이 둘 이상이고 줄 머리 `추천:` 이 있을 때만. `game-architecture` 3절의 출력 꼴이다.
- **켜지는 곳:** 사람이 보는 세션의 게임 프로젝트. `<프로젝트>/.claude/doc_nudge.off` 로 끄고, 게임 프로젝트가 아닌 폴더는 `.claude/doc_nudge.on` 으로 켠다. `GAME_HARNESS_DOC_NUDGE=0` 은 전부 끔, `=1` 은 사람이 보는지 묻지 않고 켬.
- **다시 뜨지 않게:** 양식을 띄운 뒤의 첫 멈춤은 건너뛴다. 고른 뒤의 답("B안으로 간다 …")이 선택지처럼 보여도 다시 띄우지 않는다. 양식이 이미 돌고 있으면(`background_tasks` 에 `decide.py`) 건너뛴다. 계획 모드에서는 띄우지 않는다.
- **기록:** `doc.nudge.<스킬>`(넣음) · `doc.nudge.skip`(선택지를 봤지만 안 넣음 + 이유). 선택지가 없는 답은 적지 않는다.
- **뜨는 횟수:** 이 PC 의 45일 기록으로는 일주일에 한 번꼴이다. 추천 하나만 내고 "이대로 할까요" 를 묻는 답에는 뜨지 않는다.
- **안 본 것:** 사람이 보는 세션에서의 한 바퀴(띄움 → Enter → 답을 따름 → 다시 안 뜸). 터미널 대화형 · IDE · 회사 PC 에서의 `CLAUDE_CODE_SESSION_ATTENDED` 값 — 없으면 훅이 조용히 꺼져 있다(`doc.nudge.skip` 에 `unattended` 로 남는다). 원격 세션에서 브라우저가 다른 기기에 뜨는 경우. 큰 대화에서의 토큰.

## 2026-11-19 (3) — diff-proto 는 구현을 확정하는 단계다

결정: 구조를 고른 뒤의 순서는 계획 → 구현 → 변경 설명으로 사용자 확인 → 기각은 고쳐 다시 확인 → 전부 확인되면 확정이다. 확인받은 코드가 그대로 적용된다.
- 문제: 앞 절은 diff-proto 를 버리는 시안으로 만들었다("다듬지 않는다 · 확인 뒤 다듬어 다시 쓴다"). 그러면 적용되는 코드가 확인받은 코드와 달라진다. 사용자의 뜻은 "말이 프로토지 구현을 확정하는 단계" 다(2026-11-19).
- 문제: 두 바퀴째를 돌 길이 없었다. 확인한 조각이 '묶이지 않은 변경' 으로 다시 나왔고, 무엇을 확인받았는지 어디에도 남지 않았다.
- 버린 안: 고르기 양식의 답 출력에 다음 단계를 싣기 — `/selection` 은 구조 선택이 아닌 데도 쓰이고, 대화로 답하면 출력이 없다. 구조 → 구현 → 확인은 `game-architecture` 5절에 적었다.
- 버린 안: 자동 리뷰를 사용자 확인보다 먼저 — 사용자가 기각하면 리뷰 토큰이 버려진다. 리뷰가 고친 조각은 지문이 달라져 다시 확인받는다.
- 버린 안: 확인 전에는 소스 편집을 훅으로 막기 — 작은 수정까지 막는다.
- 대가: 구조 조사를 거친 구현은 변경 설명을 한 번 이상 거친다. `.claude/diff_confirmed.json` 파일이 하나 는다. 첫 고리(구현 뒤 변경 설명을 띄운다)는 스킬 본문의 글이라 모델이 건너뛸 수 있다.
- 뒤집는 조건: 기록에서 구조 조사 뒤 `script.diffdoc` 이 따르지 않으면 Stop 훅으로 올린다. 매번 거치는 것이 무겁다는 지적이 오면 두 모듈 이상을 건드릴 때로 좁힌다.

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| `diffdoc.py` | 변경 설명을 만들 때 | `fingerprint` | 조각의 지문 | 경로 + 조각 본문의 해시. 줄 번호가 밀려도 같고 한 글자라도 바뀌면 다르다 | 확인한 뒤 바뀐 조각을 가려낸다 | 확인 |
| `decide.py` | 검토를 보낼 때 | `confirm_diff` | 확인 기록 | 확인함 + 앞서 확인한 조각의 지문을 `<프로젝트>/.claude/diff_confirmed.json` 에 쓴다. 지금 diff 에 없는 지문은 버린다 | 다음 차례 · 새 세션이 무엇을 확인받았는지 안다 | 확인 |
| `diffdoc.py` | 다음 차례 | `build` | 앞서 확인한 조각 | 이야기가 다시 담지 않은 확인 조각은 '앞서 확인한 변경' 묶음으로 접고 판정을 받지 않는다 | 확인한 것을 다시 묻지 않는다 | 확인 |
| `decide.py` | 검토를 보낼 때 | 출력 끝 | `다음:` 줄 | 기각 → 고쳐 다시 · 미정 → 확인 안 됨 · 전부 확인 → 구현이 확정됐다 | 모델이 답을 읽는 그 자리에서 다음 할 일을 안다 | 확인 |
| Claude | 2026-11-19 | `skills/selection/tests` 의 `ImplementationCycle` | 사이클 | 실제 git 저장소에서 확인 1 · 기각 1 → 고침 → `--status` 남은 것 1 → 다시 띄움(앞서 확인한 것 1) → 확정. 확정 뒤 다듬으면 그 조각이 다시 남는다 | 두 바퀴째와 새 프로세스에서의 기록 | 확인 |

- **확정은 커밋이 아니다.** 확정된 코드는 작업 사본에 그대로 있다. 커밋 · 올리기는 사용자가 시킬 때 한다.
- **훅의 낱말:** "시안 · 프로토타입" 은 뺐다. 그 말은 `game-architecture` 의 버리는 프로토타입과 겹친다. "구현 확인받자 · 바뀐 부분 보여줘" 로 건다.
- **안 본 것:** 모델이 구조 조사 5절의 새 줄을 실제로 따르는지. 커밋한 뒤의 기록(diff 가 비면 기록도 비워진다). svn 작업 사본.

## 2026-11-19 (4) — 구조 문서와 고르기 양식은 한 페이지다 · 버그 수정도 확인받는다

결정: 구조 조사는 문서와 고르기 양식을 한 탭으로 띄운다(`render.py --form`). 양식은 문서에서 읽어 만든다. 무인 실행에서는 어떤 양식도 띄우지 않는다. 버그 수정도 고친 뒤 변경 설명으로 확인받는다.
- 문제: 구조 스킬은 `render.py --open` 으로 구조 문서 탭을 열었다. 그 답에 선택지와 `추천:` 이 있어 훅이 고르기 양식 탭을 또 띄웠다. 같은 선택지가 탭 둘과 대화에 세 번 나왔다. 사용자: "이전에 HTML 로 띄우라는 지시랑 상충 … 한번에 통합"(2026-11-19).
- 문제: 스킬 본문이 띄우는 양식에는 무인 실행 차단이 없었다. 릴레이 직원은 `claude -p` 로 돈다. 구조 스킬 5절의 변경 설명이 직원 실행에서 뜨면 받을 사람이 없어 명령이 끝나지 않는다.
- 문제: 버그 수정은 구조 스킬을 타지 않아 변경 설명 고리가 없었다. 사용자: "버그 고치라고 할 때도 사용할 수 있도록"(2026-11-19).
- 버린 안: 양식 JSON 을 모델이 따로 쓰고 문서를 가리키게 하기 — 같은 선택지를 두 번 쓴다. 문서와 양식이 어긋날 수 있다.
- 버린 안: 구조 문서 HTML 에 고르기 단추를 직접 넣기 — 서버 · 답 저장 · 장부는 `decide.py` 에 있다. 엔진이 둘이 된다.
- 버린 안: 훅만 고쳐 구조 문서가 열렸으면 양식을 안 띄우기 — 탭은 하나가 되지만 고르는 곳이 없어진다.
- 버린 안: 확인 안 된 조각이 남으면 Stop 훅으로 막기 — 건너뛴 기록이 아직 없다. 작은 수정까지 막는다.
- 대가: `render.py --form` 은 문서의 꼴(선택지 표 첫 칸 `A. 이름`, `추천: B`)에 기댄다. 꼴이 다르면 문서만 열린다. 버그 수정마다 변경 설명을 한 번 거친다.
- 뒤집는 조건: 기록에서 `고르기 양식을 붙이지 못했다` 가 잦으면 양식 JSON 을 직접 쓰는 길을 더한다. 버그 수정의 확인이 무겁다는 지적이 오면 조각 둘 이상일 때로 좁힌다.

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| Claude | 2026-11-19 | `doc_nudge.find_options` | 탭이 둘 뜨는지 | 구조 스킬 4단계가 대화에 쓰라는 꼴(선택지 한 줄씩 + 추천)을 넣었다. 선택지 A · B 로 걸렸다 | `render.py --open` 은 포그라운드라 '양식이 이미 떠 있음' 에 안 걸린다 | 확인 |
| `render.py` | `--form` 으로 불릴 때 | `doc_form` | 고르기 양식 | '선택지' 절의 표나 소제목 · 추천 · 왜 네 칸 · 앞서 기각, '질문' 절의 표를 읽는다. 갈래 있는 질문은 카드, 없는 질문은 답 칸이 된다 | 양식을 두 번 쓰지 않는다 | 확인 |
| Claude | 2026-11-19 | MNYS `Saved/ClaudeArch` 의 사본 | 실제 문서에서 양식이 뽑히는지 | 구조 문서 19개 중 선택지 절이 있는 10개를 임시 폴더에 복사해 `doc_form` 에 넣었다. 처음에는 9개, 표 꼴 셋을 더 읽게 한 뒤 10개가 뽑혔다 | 내가 쓴 표본만 통과하는 읽기인지 | 확인 |
| `render.py` | `--form` 으로 불릴 때 | `_decision_questions` · 축 가르기 · `_column_options` | 실제 문서의 표 꼴 셋 | 결정이 여럿인 표(행마다 결정)는 행마다 질문. 축이 둘인 선택(`A·B·C / D·E`)은 축마다 질문. 열마다 안인 표는 머리줄에서 읽는다 | 못 읽으면 문서만 열리고 훅이 탭을 또 띄운다 | 확인 |
| `decide.py` | 양식을 내보낼 때 | `serve` 의 `doc` | 문서와 문서가 쓰는 파일 | `/doc` · `/a/<파일>` 을 토큰을 받고 내보낸다. 페이지는 문서를 위쪽 틀에 싣는다 | http 페이지는 file:// 스크립트를 못 읽는다 | 확인 |
| `render.py` | 양식에 실릴 때 | `summary_first(hide)` | 문서 첫 화면 | 선택지 · 질문 절을 접힌 근거로 내린다. 지우지 않는다 | 같은 선택지를 한 화면에 두 번 보이지 않는다 | 확인 |
| `decide.py` | 양식을 띄우기 전 | `unattended` · `blocked` | 무인 실행 | `CLAUDE_CODE_SESSION_ATTENDED=0` 이면 띄우지 않고 끝 코드 4 와 `다음:` 줄을 낸다. 신호가 없으면 띄운다 | 받을 사람이 없으면 명령이 끝나지 않는다 | 확인 |
| `diffdoc.py` | 어떤 인자로든 불릴 때 | `main` 의 첫머리 | 무인 실행 | `--status` · `--check` 에서도 같은 답을 낸다. 스킬 본문은 `--status` 를 먼저 돌리게 한다 | 이야기를 다 쓴 뒤에야 알면 그 토큰이 버려진다 | 확인 |
| Claude | 2026-11-19 | `claude -p --model haiku` 의 Bash 도구 | 신호값 | 스크립트로 환경 변수를 찍었다. 무인 실행 0, 데스크톱 세션 1 | 스크립트가 훅과 같은 신호를 보는지 | 확인 |
| Claude | 2026-11-19 | relay-agent `runners.py` | 직원 실행 방식 | `claude -p` 로 띄운다. 코드만 읽었다 | 직원 실행이 차단에 걸리는지 | 추정 |
| `doc_nudge.py` | Stop | `form_open` | 스킬이 띄운 페이지 | `render.py --form` 도 열린 양식으로 센다. 떠 있는 동안 표시해 두어 답 뒤의 첫 멈춤을 건너뛴다 | 탭을 또 띄우지 않는다 | 확인 |
| `doc_nudge.py` | UserPromptSubmit | `POINTERS` 의 `bugfix` | 버그 수정 요청 | "버그 … 고쳐" 꼴에 '고친 뒤 diff-proto 2~6 으로 확인' 한 줄을 넣는다. "버그 원인 찾아줘" 는 안 잡는다 | 구조 스킬을 타지 않는 수정에도 고리를 건다 | 확인 |
| Claude | 2026-11-19 | 내장 브라우저 | 한 페이지 | 표본 구조 문서를 `--form` 으로 띄웠다. 위에 한눈에와 Mermaid 그림, 아래에 카드 5개. B 를 고르고 Enter → 탭 닫힘 · 답 출력 · 답 파일 삭제 · 문서 HTML 유지 | 실제 화면에서 도는지 | 확인 |
| Claude | 2026-11-19 | 내장 브라우저 | 구조도가 딸린 실제 문서 | 구조도 2장이 딸린 MNYS 문서 사본을 띄웠다. 구조도는 문서 폭(904px)으로 보였다. '새 창으로 크게' 주소와 스크립트 둘이 200 으로 나갔다. file:// 주소는 0개였다 | 양식 서버가 구조도까지 내보내는지 | 확인 |
| Claude | 2026-11-19 | 네 스킬의 `tests` | 회귀 | selection 29 · game-architecture 45 · game-bootstrap 66 · game-onboard 25 통과 | 앞 절의 동작이 그대로인지 | 확인 |

- **늘 드는 몫:** MNYS 에서 6719 B 그대로다. 스킬 설명은 건드리지 않았다.
- **스위치:** `GAME_HARNESS_DOC_NUDGE=0` 은 훅과 양식을 다 끈다. `=1` 은 무인 신호가 있어도 띄운다(시험).
- **안 본 것:** 모델이 고친 구조 스킬 4단계를 실제로 따르는지. 구조도 SVG 를 못 꺼내 iframe 으로 넘어간 페이지. 실제 릴레이 직원 실행에서의 신호값. 서버를 못 띄우는 환경(`--static`)에서는 문서가 실리지 않는다.
- **버그 수정의 확인 범위:** 지금은 고칠 때마다 확인받는다. 조각 둘 이상일 때만 · 부를 때만으로 좁힐지는 사용자가 정한다.

## 검증 안 된 것

- svn 경로 (`evidence.py`) — 작성 머신에 svn 없음
- 실제 Unity 프로젝트 (가짜 프로젝트로만)
- 대화형 세션 — 평가는 전부 헤드리스(`claude -p`)였다. 대화형에서는 권한 프롬프트가 뜨는 점이 다르다
- 대화형 세션에서 PowerShell 도구로 한글 인자 명령이 파싱 실패하는지 (헤드리스에서만 관찰)
- `diagram_view.py` 를 실제 Claude Code 세션의 Stop 에서 — 문서의 입력 형식대로 만든 stdin 으로만 시험했다. Windows 의 `os.startfile` 열기도 미확인
- 스키마 2 를 실제 UE 엔진 인덱스·Windows(번들 SQLite 3.35~3.53)에서: 실행 계획, optimize 시간·디스크, 소유권 분할로 잃는 참조 수
- 실제 UE 전체 엔진 clangd 인덱스(`engine_cdb.py` → `--mode bg --unity 8`): 끝까지의 시간 · 메모리 · DB 크기 · 오류 묶음 비율 (2026-10-14 진행 중)
- `engine_cdb.py` 를 소스 빌드 엔진 · UE 5.6 이하 · Unity 에서
- 평가 케이스가 MNYS 1인 개발자 문맥에 치우쳐 있다 — 팀 프로젝트의 커밋 습관에서 변경 이력 신호가 어떻게 나오는지 모름

## 2026-11-19 (5) — 문서 메모: 보다가 그 자리에서 적어 Claude 로 보낸다

결정: `render.py` 가 만든 HTML 에 문서 메모 칸을 싣는다. 글을 긋거나 제목 · 그림 옆 ✎ 를 눌러 적는다. 'Claude 로 열기'는 `claude-cli://` 주소로 그 프로젝트에 새 세션을 열고 요청을 채운다. '복사'는 같은 글을 클립보드에 둔다. 손으로 쓴 HTML 에는 `render.py --attach` 로 붙인다.
- 문제: 사용자: "나중에 보고서 변경되어야 하는 부분이 보이면 다른 데에 일일이 적기도 힘들어. 클로드에 빠르게 요청하기도 어렵고"(2026-11-19). 구조도는 "문제가 있을 때 바로바로 캐치해서 보내주는 게 필요".
- 문제: 그때는 떠 있는 양식 서버도 기다리는 세션도 없다. 고르기 양식(`decide.py`)은 세션이 띄운 동안만 답을 받는다.
- 버린 안: 문서를 볼 때마다 `render.py --form` 처럼 서버로 띄우기 — 보려면 먼저 Claude 에 시켜야 한다. 그것이 어렵다는 요청이다.
- 버린 안: 메모를 문서 옆 파일로 저장하기 — 파일로 연 페이지는 파일을 못 쓴다. 늘 떠 있는 서버를 두면 설치물이 는다.
- 버린 안: 데스크톱 앱 주소(`claude://`)로 열기 — 요청과 폴더를 싣는 인자가 문서에 없다.
- 버린 안: 요청 글에 처리 규칙을 길게 싣기 — 한글 한 자가 주소에서 9자다. 규칙은 구조 스킬 본문에 두고 요청에는 한 줄만 싣는다.
- 대가: 메모는 그 브라우저의 저장소에 남는다. 다른 PC · 휴대폰으로 따라가지 않는다. 주소가 2,000자를 넘으면 폴더만 열리고 글은 붙여 넣는다. 열리는 것은 새 세션이라 앞 대화를 모른다.
- 뒤집는 조건: 주소가 등록되지 않은 PC 가 많으면 '복사'를 앞에 둔다. 보낸 메모가 처리됐는지 문서에서 보고 싶다는 요청이 오면 메모를 파일로 받는 길을 다시 본다.

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| Claude | 2026-11-19 | MNYS `Saved/ClaudeArch` | 사용자가 보는 문서의 종류 | HTML 63개 가운데 `.md` 에서 그린 것은 19개다. 나머지는 직원이 손으로 쓴 보고 · 검수 · 구조도 페이지다 | `render.py` 산출물에만 실으면 대부분이 빠진다 | 확인 |
| Claude | 2026-11-19 | Claude Code 문서 `deep-links` | 주소의 꼴 | `claude-cli://open?cwd=<절대 경로>&q=<요청>`. 요청은 채워지기만 하고 Enter 를 눌러야 간다. `q` 는 5,000자까지다. 네트워크 경로는 받지 않는다 | 서버 없이 보내는 길 | 확인 |
| Claude | 2026-11-19 | 이 PC 의 레지스트리 | 주소 등록 | `HKCU\Software\Classes\claude-cli` 가 있다. 대화형 세션에서 한 번 보내면 등록된다 | 이 PC 에서 열리는지 | 확인 |
| Claude | 2026-11-19 | Chromium `platform_util_win.cc` | 주소 길이 | Windows 에서 2,048자 넘는 바깥 프로그램 주소를 버리는 검사가 있다. 지금은 기능 깃발 뒤에 있다 | 긴 요청이 조용히 사라질 수 있다 | 추정 |
| `render.py` | HTML 을 만들 때 | `notes_block` | 문서 메모 칸 | `notes.html` 을 싣는다. 원본은 HTML 폴더 기준 상대 경로, 루트는 올라갈 폴더 수로 적는다. 절대 경로를 박지 않는다 | 폴더째 옮겨도 맞는다 | 확인 |
| `render.py` | HTML 을 만들 때 | `project_root` | 여는 폴더 | `--project` 가 없으면 문서 위쪽에서 `.claude` · `.git` · `.svn` · `ProjectSettings` · `*.uproject` 를 찾는다. 홈 폴더는 치지 않는다 | `--project` 없이 그린 문서도 그 프로젝트에서 열린다 | 확인 |
| `render.py` | `--form` 으로 실릴 때 | `render_html` | 양식 페이지 | 메모 칸을 싣지 않는다. 틀 안에서 열려도 켜지지 않는다 | 양식에는 기각 이유 · 답 칸이 있다. Enter 가 양식을 보낸다 | 확인 |
| `render.py` | `--attach` · `--detach` | `attach` | 손으로 쓴 HTML | `</body>` 앞에 넣는다. 다시 붙이면 바꿔 끼운다. 떼면 원본과 바이트가 같다. 줄 끝을 지킨다 | 직원 문서를 고치지 않고 얹는다 | 확인 |
| `notes.html` | 페이지가 열릴 때 | `where` · `figs` | 메모의 자리 | 바로 앞 제목과 그림 번호를 붙인다. 그은 글은 40자까지 인용한다 | 앞 대화를 모르는 세션이 그 자리를 찾는다 | 확인 |
| `notes.html` | 보낼 때 | `link` · `send` | 주소와 클립보드 | 먼저 클립보드에 복사한다. 주소가 `max` 를 넘으면 `q` 를 빼고 폴더만 연다. 보낸 메모는 '보냄'으로 흐려 다음에 다시 싣지 않는다 | 주소가 안 열려도 붙여 넣으면 된다 | 확인 |
| Claude | 2026-11-19 | 내장 브라우저 | 적고 보내기 | MNYS 구조 문서 사본에서 제목 ✎ · 그림 메모 · 구조도 안의 글 긋기로 3개를 적었다. 주소의 `q` 를 풀면 복사되는 글과 같았다(950자). 긴 메모를 더하면 폴더만 여는 주소가 됐다. 다시 열어도 남았다 | 실제 화면에서 도는지 | 확인 |
| Claude | 2026-11-19 | 내장 브라우저 | 손으로 쓴 HTML | 직원 검수 문서와 구조도 페이지 사본에 붙였다. 제목 5곳 · 그림 1곳에 ✎ 가 붙었다. 메모 칸을 빼면 원본과 같았다 | 남의 문서에서도 도는지 | 확인 |
| `render.py` | 구조도를 SVG 로 내보낼 때 | `_plain_fig` | 메모 칸을 붙인 구조도 페이지 | 메모 칸을 뺀 사본을 내보내기 도구에 준다. 도구는 페이지의 `<style>` 을 전부 SVG 에 담는다 | 붙인 채로 내보내면 문서의 그림마다 메모 칸 스타일이 실렸다(문서가 22 KB 늘었다) | 확인 |
| Claude | 2026-11-19 | MNYS 구조 문서 사본 | 붙인 뒤 다시 그리기 | 구조도 페이지 2장에 붙이고 문서를 다시 그렸다. 붙이기 전의 문서와 글이 같았다 | 폴더째 붙여도 그림이 그대로인지 | 확인 |
| Claude | 2026-11-19 | 구조 스킬의 `tests` | 회귀 | 51개 통과. 평소 출력과 끝 코드는 그대로다 | 무인 실행이 쓰는 길이 그대로인지 | 확인 |

- **안 본 것:** 브라우저에서 'Claude 로 열기'를 눌러 터미널이 뜨는 것. 누르면 사용자 PC 에 창이 떠서 누르지 않았다. 파일로 연 페이지(`file://`)에서의 저장 · 복사는 http 로 띄워 대신 봤다. 경로 계산은 파일 주소를 넣어 봤다. 휴대폰 화면.
- **사용자가 정할 것:** MNYS 의 직원 문서에 붙일지. 직원 지침에 `--attach` 한 줄을 넣어야 새 문서에도 붙는다.

## 2026-11-19 (6) — 코드 규약: 주석을 남발하지 않는다

결정: 코드 규칙(`rules/code.md`)에 주석 네 줄을 넣는다. 알 수 없는 것에만 단다. 코드를 다시 말하는 주석 · 구획 줄 · 바꾼 기록 · 지운 코드는 쓰지 않는다. 함수 하나에 0~1개가 보통이다. 남의 주석은 건드리지 않는다. 구현 후 리뷰의 규칙 축이 이 파일을 규칙 출처로 읽는다.
- 문제: 사용자: "코드 규약에서는 주석을 많이 남발하지 않게 제어는 필요할 듯"(2026-11-19). 코드 규칙에는 함수 꼴만 있고 주석 줄이 없었다.
- 버린 안: 변경 설명 페이지에서 주석 줄 수를 세어 막기 — 넘는 기준을 정할 기록이 없다. 필요한 주석까지 막는다.
- 버린 안: 전역 공용 규칙에 넣기 — 코드를 안 만지는 세션에도 실린다. 코드 규칙은 C++ · C# 파일을 다룰 때만 실린다.
- 대가: 글로 된 규칙이라 강제가 아니다. 리뷰를 건너뛰는 작은 수정에서는 규칙 글만 남는다.
- 뒤집는 조건: 리뷰 기록에 주석 위반이 되풀이되면 변경 설명 페이지에 새 주석 줄 수를 싣는다.

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| Claude Code | C++ · C# 파일을 읽거나 쓸 때 | `~/.claude/rules/game-harness-code.md` | 주석 규칙 | `rules/code.md` 를 설치가 복사한 파일이다. 경로가 맞는 파일을 다룰 때만 실린다 | 늘 드는 비용이 없다 | 확인 |
| 리뷰 서브에이전트 | 구현 후 리뷰의 규칙 축 | `references/review.md` 3절 | 규칙 출처 | 하네스 코드 규칙 파일을 출처에 더했다. 새 주석이 코드를 다시 말하거나 바꾼 기록이면 위반이다 | 글 규칙을 한 번 더 본다 | 확인 |
| Claude | 2026-11-19 | `test_install_code_rule` | 설치 | 설치본이 원본과 같다 | 규칙이 한 곳에만 있는지 | 확인 |

- **안 본 것:** 규칙을 넣은 뒤 실제 구현에서 주석이 줄었는지.

## 2026-11-25 — 이름을 지어내지 않는다

결정: 공용 규칙의 "지어낸 이름은 처음에 한 번 푼다"를 "이름을 지어내지 않는다"로 바꾼다. 작업하다 붙인 이름도 답에 쓰지 않는다. 현업 용어가 없으면 파일, 함수, 애셋 이름을 댄다.
- 문제: 사용자: "작업하는 중에 계속 자기만의 언어로 얘기한다. 업계에서 통용되는 용어로 얘기해 달라. 헷갈릴 때가 너무 많다"(2026-11-25). 현업 용어 규칙을 넣은 날 다시 나온 말이다.
- 문제: 옛 규칙은 한 번 풀면 지어낸 이름을 계속 써도 됐다. 긴 대화와 컨텍스트 요약 뒤에는 풀이가 사라지고 이름만 남는다.
- 버린 안: 지어낸 이름을 답마다 다시 풀기. 답이 길어지고, 그 이름은 팀의 다른 사람에게 통하지 않는다.
- 대가: 이름 하나로 줄이던 것을 풀어 쓰니 문장이 길어진다. 큰 프로젝트에서는 상시 컨텍스트가 예산에 닿았다. 다음에 공용 규칙을 더하려면 다른 줄을 빼야 한다.
- 뒤집는 조건: 풀어 쓴 설명이 되풀이돼 답이 눈에 띄게 길어지면, 사용자가 붙인 이름만 쓰도록 좁힌다.

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| Claude | 2026-11-25 | 한 세션의 답 561개(149,352자) | 지어낸 말이 나온 횟수 | '시험' 235번(테스트를 이렇게 불렀다), '묶음' 36번, '장부' 35번, '변경 설명' 21번, '꼴' 16번 | 사용자가 읽은 양을 본다 | 확인 |
| Claude | 2026-11-25 | 이 저장소 | 지어낸 말 12개가 남은 곳 | 저장소 전체로 30개 파일 145곳이다. 스킬 폴더만 세면 22개 파일 113곳이다(테스트 4개 파일 25곳 포함) | 모델은 읽은 글의 말을 따라 쓴다 | 확인 |
| Claude | 2026-11-25 | `tools/context_budget.py` | 상시 컨텍스트 크기 | 기본 4,757 B, 큰 프로젝트 7,000 B. 예산은 7,000 B 다 | 예산을 넘지 않는지 | 확인 |

- **안 본 것:** 규칙을 바꾼 뒤 지어낸 이름이 실제로 줄었는지. 남은 145곳을 한 번에 바꿀지는 사용자 답을 기다린다.

## 2026-11-25 (2) — 지어낸 말을 현업 용어로 바꿨다

결정: 스킬 본문, 스크립트 출력, 테스트 문구의 지어낸 말을 한 번에 바꿨다. 이 문서의 앞 절은 기록이라 옛 말 그대로 둔다. 앞 절을 읽을 때는 아래 표로 맞춘다.

| 옛 말 | 지금 쓰는 말 |
|---|---|
| 끝 코드 | exit code |
| 무인 실행 | 헤드리스 실행 |
| 고르기 양식, 양식 | 선택 폼, 폼 |
| 결정 장부, 팀 피드백 장부 | 결정 로그, 팀 피드백 로그 |
| 재현 고리 | 재현 루프 |
| 국소 패치 | 땜질 수정 |
| 변경 설명 | diff-proto 페이지 |
| 묶음, 조각, 지문 (diff 기능에서) | 그룹, hunk, 해시 |
| 시험 | 테스트 |
| 쪽 (위키에서) | 페이지 |

- 문제: 규칙만 바꾸면 스킬 본문과 스크립트 출력에 남은 옛 말을 모델이 다시 따라 쓴다.
- 버린 안: 파일을 고칠 때마다 바꾸기. 같은 날 먼저 정한 안이다. 남은 양(스킬 폴더 22개 파일 113곳)을 세어 본 뒤 사용자가 한 번에 바꾸기로 정했다.
- 대가: 스크립트 출력이 바뀌었다. `헤드리스 실행`, `폼 오류`, `결정 로그:` 같은 줄을 읽는 쪽은 새 문구를 본다. 훅은 사용자 입력의 "양식으로 골라줘"와 "폼으로 골라줘"를 둘 다 받는다.
- 뒤집는 조건: 팀에서 다르게 부르는 말이 나오면 그 말로 바꾼다.

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| Claude | 2026-11-25 | 스킬 폴더, `rules`, `tools`, README, GUIDE, WRITING, 표본 문서 | 치환 | 43개 파일 325줄. 조사는 받침에 맞춰 고쳤다 | 읽히는 글에서 옛 말을 없앤다 | 확인 |
| Claude | 2026-11-25 | 테스트 폴더 넷 | 테스트 | 171개 통과(구조 51, 부트스트랩 66, 온보드 25, 선택 29) | 출력 문구를 읽는 코드가 안 깨졌는지 | 확인 |
| Claude | 2026-11-25 | `tools/context_budget.py` | 상시 컨텍스트 크기 | 기본 4,757 B, 큰 프로젝트 7,000 B 로 그대로다 | 스킬 설명이 길어졌는지 | 확인 |

- **두었다:** `cindex` 의 유니티 묶음, 경로 조각, 재정의한 쪽은 뜻이 달라 그대로다. 위키 하네스(jokate-wiki)는 다른 저장소라 이번에 안 바꿨다.
- **안 본 것:** 바꾼 뒤 모델의 답에서 옛 말이 실제로 줄었는지.

## 2026-11-26 — 문서는 판정과 피드백을 받는 폼으로 보인다

결정: 코드 검수는 핵심만 확인받는다. 설계 포인트 문서가 맨 위, 핵심 hunk 그룹이 그 아래이고 나머지 hunk 는 접혀서 판정하지 않는다. 고를 것이 없는 문서(검수 · 판정 · 보고)는 절마다 '확인함 · 다시' 와 피드백을 받는다. 문서 여러 개와 남이 쓴 HTML 도 한 페이지에 모은다.
- 문제: 사용자: "코드를 보여 달라고 하면 하네스 문서(selection · diff-proto)가 아니라 완전 초기에 보여 주던 문서가 간헐적으로 나온다. 무조건 실시간 피드백이 가능한 문서로 보여야 한다. 검수가 그래야 빠르다"(2026-11-26).
- 문제: diff-proto 페이지는 diff 전체를 판정하게 했다. 양이 많아 미정으로 넘어갔고, 그 자리를 입력 칸 없는 HTML 이 채웠다. `render.py --form` 은 선택지가 없으면 입력 칸 없는 문서를 열었다.
- 버린 안: 모든 hunk 를 판정받기. 사용자가 모든 코드를 볼 수는 없다고 했다. 나머지를 버튼 하나로 통과시키기. 안 본 코드에 확인 기록이 남는다. 한 번에 통과시키는 버튼은 2026-11-19 에 빼기로 했다.
- 버린 안: 문서 끝에 피드백 칸 하나. 어느 절 얘기인지 다시 적어야 한다.
- 대가: 2026-11-19 의 '확인받은 코드가 그대로 적용된다' 가 '핵심은 확인받고 나머지는 자동 리뷰와 테스트가 본다' 로 바뀌었다. 어느 hunk 가 핵심인지는 쓰는 쪽이 고른다. 폼 서버가 떠 있는 동안만 답할 수 있다.
- 뒤집는 조건: 접힌 나머지에서 버그가 두 번 나오면 핵심에 넣는 기준을 넓힌다. 절마다 누르는 것이 번거롭다는 말이 나오면 문서에 판정 하나만 받는다.

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| 사용자 | 2026-11-26 | 선택 폼 | 코드 검수 방식, 보고 문서 방식 | 2번 A(핵심 보기), 3번 A(절마다 판정과 피드백)를 골랐다. 4번에는 "하네스 문서로 띄울 수 있게 종합하는 방법을 지원하라"고 적었다 | 무엇을 만들지 정한다 | 확인 |
| `diffdoc.py` | 이야기 JSON 과 `--doc` 을 받을 때 | `skills/selection/scripts` | 핵심 그룹과 접힌 나머지 | 이야기가 담지 않은 hunk 를 '나머지 변경' 으로 접는다. 판정은 받지 않고 '보지 않음' 으로 적는다 | 볼 양을 줄인다 | 확인 |
| `render.py --form` | 선택지가 없는 문서, 문서 여러 개, HTML 을 받을 때 | `skills/game-architecture/scripts` | 문서 확인 페이지 | h2 마다 판정 칸을 단다. 제목이 안 맞는 절은 문서 아래에 모은다 | 판정할 곳이 없는 절을 없앤다 | 확인 |
| Claude | 2026-11-26 | 테스트 폴더 넷 | 테스트 | 180개 통과(선택 35, 구조 54, 부트스트랩 66, 온보드 25) | 옛 동작을 기대하던 문구를 고쳤는지 | 확인 |
| Claude | 2026-11-26 | 실제 diff 사본(22개 파일 · hunk 26개) | 코드 검수 페이지 | 설계 문서의 표와 그림이 맨 위에 그려졌다. 핵심 2그룹에 버튼이 있고 나머지 22개는 접혔다. 보낸 판정과 피드백이 명령 출력으로 돌아왔다 | 끝에서 끝까지 도는지 | 확인 |
| Claude | 2026-11-26 | 손으로 쓴 검수 HTML 사본 둘 | 문서 확인 페이지 | 절 8개에 판정 칸이 붙었다. 절을 상자로 감싼 문서에서 칸이 끝으로 밀리는 것을 고쳤다. 판정이 명령 출력으로 돌아왔다 | 남이 쓴 HTML 도 되는지 | 확인 |
| `diffdoc.py` | match 에 `경로:시작-끝` 이 올 때 | `skills/selection/scripts` | 줄 범위 hunk | 새 파일 쪽 줄 번호로 자른 줄만 그룹에 보인다. 남은 줄은 '나머지 변경' 에 접힌다. 그 hunk 는 `partial` 로 적힌다 | 새 파일은 hunk 하나가 파일 전체다. 핵심 그룹이 +621줄 · +412줄이었다 | 확인 |
| Claude | 2026-11-26 | 같은 diff 사본 | 줄 범위 검수 페이지 | 핵심 그룹 3개 · 판정받을 줄 132. 헤더는 `@@ 94–115줄 @@` 꼴이다. 나머지에 hunk 24개와 남은 줄 5덩어리가 접혔다. 셋 다 확인하자 `hunk 2/2 · 그 가운데 2개는 핵심 줄만 봄` 이 찍혔다 | 끝에서 끝까지 도는지 | 확인 |
| Claude | 2026-11-26 | 테스트 폴더 넷 | 테스트 | 181개 통과(선택 36, 구조 54, 부트스트랩 66, 온보드 25) | 줄 범위를 더한 뒤 | 확인 |
| Claude | 2026-11-26 | scan.md 양식으로 쓴 사본 | `render.py --form` | 옛 양식(숫자 칸)은 "안을 0개만 읽었다" 로 문서 확인 페이지에 떨어졌다. 첫 칸을 `A. 이름` 으로, 추천 밑에 왜 네 칸을 넣자 선택 폼이 붙었다 | scan.md 가 약속한 '후보마다 고름' 이 실제로 되는지 | 확인 |

- **두었다:** `render.py --open` 과 `--attach` 옵션은 그대로다. 없앨 범위는 사용자가 아직 고르지 않았다. 문서 훅을 켤지도 고르지 않았다. 스킬 본문과 참고 문서의 `--open` 안내는 `--form` 으로 바꿨다.
- **안 본 것:** 실제 마우스 클릭. 내장 브라우저 창 폭이 0 이라 버튼은 스크립트 click() 으로 눌렀다. 좌표 클릭은 세 버튼이 한 좌표로 잡혀 미정 3 이 됐다. 폰 화면에서 판정 칸을 누르기 편한지. HTML 이 옆 파일(영상 · 그림)을 상대 경로로 부를 때. 규칙을 넣은 뒤 입력 칸 없는 HTML 이 실제로 안 나오는지.

## 2026-11-27 — 남은 지어낸 말 2차 치환

결정: 2026-11-25 에 승인 표에 없어 남긴 말을 바꿨다. 이 문서의 앞 절은 기록이라 옛 말 그대로 둔다.
- 문제: 사용자: "맨날 나오는 클로드의 관성 언어 — 적절한 언어로 표현될 수 있도록"(2026-11-27). 스킬 본문과 출력이 그 말로 쓰여 있어 모델이 따라 쓴다.
- 버린 안: 걸릴 때마다 고치기. 2026-11-25 에도 버렸다.
- 대가: 출력 태그 `[낡음]` 이 `[stale]` 로 바뀐다. 이미 만든 프로젝트 CLAUDE.md 에는 옛 태그 안내가 남는다. 출력 줄이 '→ index' 를 같이 내서 할 일은 같다.
- 뒤집는 조건: 바꾼 말이 더 헷갈리면 그 낱말만 되돌린다.

| 옛 말 | 지금 쓰는 말 |
|---|---|
| 뼈대(위키) | 스켈레톤 |
| 뼈대(엔진 인덱스용 프로젝트 복사) | 소스 복사본 — UE 에서 스켈레톤은 Skeleton 애셋이라 섞지 않는다 |
| 낡음, 낡은 | stale |
| 흩어짐 | 파편화 |
| 풀리는 조건 | 해소 조건 |
| 꼴 | 자리마다 형식, 패턴, 컨벤션, 문구 |

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| 사용자 | 2026-11-27 | 선택 폼 | 2차 치환 | '같이 바꾼다', '올리고 병합 · 받기' 를 골랐다. 새 이름 칸은 비워 보냈다 | 범위를 정한다 | 확인 |
| Claude | 2026-11-27 | 테스트 폴더 넷 | 테스트 | 181개 통과(선택 36, 구조 54, 부트스트랩 66, 온보드 25) | 출력 문구를 기대하던 테스트를 같이 고쳤는지 | 확인 |

- **두었다:** '흩어져 있다' 같은 보통 동사. '뒤집는 조건' 은 새 이름을 사용자가 고르면 바꾼다.

## 2026-11-29 — '뒤집는 조건' 을 '재검토 조건' 으로

결정: 추천 밑 왜 네 번째 칸의 이름을 '재검토 조건' 으로 바꿨다. 뜻은 그대로다. 무엇이 바뀌면 이 결정을 다시 볼지 적는다. 이 문서의 앞 절은 기록이라 옛 이름 그대로 둔다.
- 문제: 사용자: "뒤집는 조건이라고 하니까 뭔가 이해가 안되거든"(2026-11-27). 지어낸 말이라 읽을 때마다 뜻을 다시 풀어야 한다.
- 버린 안: 반례 — 지금 추천을 깨는 사례를 뜻한다. 지금 아는 반례는 반대 검토 표가 맡는다. 다시 볼 때 — 다른 칸과 형식이 안 맞는다.
- 대가: 옛 문서와 이 문서의 앞 절에는 옛 이름이 남는다. `render.py` 는 두 이름을 같은 칸으로 읽는다. 폼 JSON 의 키 `flip` 은 그대로다.
- 재검토 조건: 써 보니 지금 아는 반례를 적는 일이 더 많으면 '반례' 로 바꾼다.

| 누가 | 언제 | 어디서 | 무엇을 | 어떻게 | 왜 | 확신 |
|---|---|---|---|---|---|---|
| 사용자 | 2026-11-29 | 선택 폼 | 새 이름 | '재검토 조건' 을 골랐다 | 이름을 정한다 | 확인 |
| Claude | 2026-11-29 | 테스트 폴더 넷 | 테스트 | 181개 통과(선택 36, 구조 54, 부트스트랩 66, 온보드 25). 옛 이름 문서가 같은 칸으로 읽히는지 두 군데 더 봤다 | 옛 문서가 깨지지 않는지 | 확인 |

- **바꾼 곳:** 공용 규칙, `decide.py` 의 칸 이름과 경고, `page.html`, `render.py` 의 검사와 폼 읽기, 문서 훅의 JSON 예, 스킬 본문, `docs/READING.md`.
