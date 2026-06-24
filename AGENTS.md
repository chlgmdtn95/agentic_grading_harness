# AGENTS.md

LLM-based auto-grading pipeline for programming assignments. One assignment = one folder (e.g. `assignments/assign1/`), structured as 3 isolated stages: `pre/grade/post`.

This file is the entry point. Skim it, then jump to whichever doc applies to the current task.

**Repo root has no executable code.** This is a documentation harness: a driver agent reads the docs and generates per-assignment scripts under `assignments/<slug>/`.

**Starting fresh? Follow `docs/workflows/grade.md`.** In Claude Code, `/grade` is a compatibility command for that same workflow. The workflow walks discovery → scaffold → pre → grade → post with a visible task list and confirmation gates, and it also covers resume detection.

`assignments/` is created on demand and won't exist in a fresh clone.

## Read before starting

| Doc | When |
|---|---|
| `ARCHITECTURE.md` | Whole pipeline at a glance |
| `docs/SCHEMA.md` | Touching `rubric.json` / parsed / merged JSON |
| `docs/CONVENTIONS.md` | Always (Unicode normalization, learner ID matching, runNN, gitignore) |
| `docs/harness/{pre,grade,post}.md` | Working on a specific stage |
| `docs/harness/critique.md` | Pre- and grade-critique loops |
| `docs/references/llm-endpoint.md` | Batch endpoint setup (sLM vs API choice in Phase 0) |
| `docs/examples/*.md` | Common agent task recipes (find ungraded, regrade single, etc.) |
| `{assignment}/ASSIGNMENT.md` | Per-assignment specifics (endpoint URL, timeouts, special-case logic) |

## Standard per-assignment layout

```
{assignment}/
├── ASSIGNMENT.md    # assignment-specific notes
├── pre/             # preprocessing
├── grade/           # grading
└── post/            # postprocessing
```

Full tree in `ARCHITECTURE.md`.

## Absolute rules

- **Normalize learner names / filenames to a single Unicode form before comparing.** Korean on macOS APFS uses NFD but external CSV/stdin uses NFC — first thing to suspect when a Korean name lookup fails. Generalize: pick one normalization form per project and apply it everywhere. See `docs/CONVENTIONS.md`.
- **Match learners by the exact tuple `(ID, normalized full name)` unless the assignment explicitly documents a weaker policy.** Never fall back to last-N-digits of the ID — real collision cases exist.
- **Regrade is expensive.** Before force-regrade, mass parsed-cache changes, or folder moves, report the affected count (students × questions) and wait for user confirmation.
- **No staleness heuristics.** Don't decide a result is stale based on mtime, score=0, or "before commit X". Only use criteria the user explicitly named. When unsure, ask.
- **Per-task details are NOT in these docs.** Rubric input format, LMS filename pattern, LLM prompt wording, HTML report layout — driver agent should ask the user for samples or preferences, not invent them.

---

## 한국어 요약

대학 프로그래밍 과제 LLM 자동 채점 파이프라인. 과제별 폴더(`assignments/{...}/`) 안에 `pre/grade/post` 3단계 격리.

**작업 시작 전**: 위 표대로 해당 doc 먼저 읽기.

**진입점**: 새 평가는 `docs/workflows/grade.md`를 따른다. Claude Code에서는 `/grade`가 같은 워크플로의 호환 명령이다. discovery → scaffold → pre → grade → post를 task list로 진행하고 phase마다 사용자 컨펌을 받는다.

**레포 루트에 실행 코드 없음.** 스크립트는 워크플로 진행 중에 `assignments/<slug>/` 아래에 driver agent가 생성. `assignments/` 폴더는 필요할 때 만들어짐 (clone 직후엔 없음).

**절대 규칙**:
- 한글 파일명·이름은 **NFC 통일** (macOS는 NFD, 외부 CSV·stdin은 NFC. 한글 매칭 실패의 첫번째 의심).
- 학습자 매칭은 기본적으로 **(정확한 학번, NFC 정규화된 이름) 튜플**만. 끝자리 fallback 금지.
- **재채점은 비쌈**: 강제 재채점·대량 parsed 변경 전 영향 수치 보고 후 컨펌.
- **stale 판단 휴리스틱 금지**: mtime·점수=0 같은 추정 X. 명시 기준만.
- **per-task 디테일은 docs에 없음**: 강의자 rubric 형식·LMS 파일명 패턴·LLM 프롬프트 문구·HTML 레이아웃은 사용자에게 샘플 요청. 추측 금지.
