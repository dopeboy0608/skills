# dopeboy skills

> 🇺🇸 [English README](./README.md)

기능 설계, 코드 리팩터링, 정렬을 위한 AI 에이전트 스킬 모음입니다. **Claude Code**, **OpenCode**, **Cursor**, **Codex**, **Windsurf** 등 [skills.sh](https://skills.sh) 형식을 지원하는 모든 에이전트에서 사용할 수 있습니다.

| 스킬 | 설명 |
| --- | --- |
| [`feature-analysis`](https://github.com/dopeboy0608/skills/wiki/feature-analysis) | **기획 리뷰 전에** 피처를 사전 분석합니다. 정책 문서와 Figma를 읽고 영역별 기준 문서를 정한 뒤, 문서 간·문서 내부의 어긋남과 기존 코드 정책과의 충돌을 목록화해 탭 3개(기획 리뷰, 개발자 노트, 클릭형 시나리오 데모)짜리 아티팩트 하나로 냅니다. FE·BE 모두 사용할 수 있습니다. |
| [`feature-strategy`](https://github.com/dopeboy0608/skills/wiki/feature-strategy) | 기획·디자인이 큰 피처를 "큰 흐름 먼저, 상세는 점진적으로" 구현합니다. 스토리 요구사항 정의 → 하위 작업 로드맵 → 하위 작업별 구현 순서로 진행하며, **커밋 전마다 사람이 확인**합니다. API 계약이 미정이어도 진행할 수 있는 mock 전략을 포함합니다. |
| [`fowler-refactor`](https://github.com/dopeboy0608/skills/wiki/fowler-refactor) | 마틴 파울러의 리팩터링 카탈로그를 적용합니다. 인터뷰 → Before/After 제안 → 승인 후 적용 순서로 진행하며, **기존 호출처에 Breaking Change가 없습니다.** |
| [`code-organizer`](https://github.com/dopeboy0608/skills/wiki/code-organizer) | React/TypeScript 코드의 import와 훅·상태·ref·이펙트 선언을 **로직 변경 없이** 정렬합니다. |

각 스킬의 한국어 번역본은 플러그인 밖 [위키](https://github.com/dopeboy0608/skills/wiki/)에 스킬별 페이지(`<스킬 이름>`)로 있으며 사람이 읽기 위한 것입니다. 에이전트는 `SKILL.md`만 읽습니다.

---

## 설치

두 방법 중 **하나만** 고르세요. Claude Code에 둘 다 설치하면 같은 스킬이 두 번씩 보입니다.

### Claude Code (플러그인)

```bash
claude plugin marketplace add dopeboy0608/skills
claude plugin install dopeboy0608-skills
```

세션 안에서는 `/plugin marketplace add dopeboy0608/skills`, `/plugin install dopeboy0608-skills`, `/reload-plugins` 순서로 실행합니다. 한 번에 설치하려면 `/plugin install dopeboy0608-skills --marketplace dopeboy0608/skills`를 실행합니다.

플러그인으로 설치한 스킬은 앞에 플러그인 이름이 붙어 `/dopeboy0608-skills:feature-analysis`, `/dopeboy0608-skills:feature-strategy`, `/dopeboy0608-skills:fowler-refactor`, `/dopeboy0608-skills:code-organizer`로 표시되고 실행됩니다.

### 모든 에이전트 (npx)

Claude Code, OpenCode, Cursor, Codex, Windsurf 등에서 쓸 수 있습니다. **Node.js >= 22.20.0**이 필요합니다 (`nvm install 22 && nvm use 22`).

```bash
# 인터랙티브: 스킬과 에이전트를 직접 선택 (현재 프로젝트에 설치)
npx skills@latest add dopeboy0608/skills

# 전역 설치: 모든 프로젝트에서 사용
npx skills@latest add dopeboy0608/skills -g

# 특정 스킬만 설치
npx skills@latest add dopeboy0608/skills --skill fowler-refactor

# 특정 에이전트에만 설치
npx skills@latest add dopeboy0608/skills --skill code-organizer --agent opencode
```

이 방법으로 설치한 스킬은 `/feature-analysis`, `/feature-strategy`, `/fowler-refactor`, `/code-organizer`로 실행합니다. Claude Code에서는 설치 후 재시작하거나 세션에서 `/reload-skills`를 실행하세요.

### 업데이트

```bash
# 플러그인
claude plugin marketplace update dopeboy-skills
claude plugin update dopeboy0608-skills

# npx
npx skills@latest update
```

### 제거

```bash
# 플러그인
claude plugin uninstall dopeboy0608-skills
claude plugin marketplace remove dopeboy-skills

# npx
npx skills@latest remove fowler-refactor
npx skills@latest remove --global code-organizer
```

---

## feature-analysis

```
/feature-analysis <링크…>                     # npx
/dopeboy0608-skills:feature-analysis <링크…>  # Claude 플러그인
```

**자동으로 실행되지 않습니다.** 정책 문서와 디자인(Figma) 링크를 함께 넘기세요.

- 시작할 때 한 번에 묻습니다: 역할(FE / BE / 둘 다), 영역별 기준 문서(정책서 vs 디자인), 코드베이스 참조 여부(기준 브랜치, 시작점).
- 문서 간 어긋남, 디자인 내부 불일치(이전 화면에서 붙여넣은 컬럼·문구), UI 흐름 문제, 기존 코드 정책과의 충돌을 스크린샷 또는 원문 인용을 근거로 목록화합니다.
- 탭 3개짜리 아티팩트 하나로 냅니다: **기획 리뷰**(회의 참석자 전체용), **개발자 노트**(Markdown 내보내기), 디자인 토큰을 적용한 클릭형 **시나리오 데모**.
- 리뷰까지만 다룹니다. 구현 계획이나 착수는 하지 않습니다. 사실 조사는 에이전트가, 결정은 회의가 합니다.

---

## feature-strategy

```
/feature-strategy                     # npx
/dopeboy0608-skills:feature-strategy  # Claude 플러그인
```

**자동으로 실행되지 않습니다.** 위 명령어로 명시적으로 호출하세요.

- **Phase A, 스토리 사전 정의**: 디자인 → 요구사항 문서(화면 구성, FR, 필드, 정책, 확인 필요 사항)를 스토리 본문에 정리합니다.
- **Phase B, 하위 작업 플래닝**: 스토리를 코드와 크로스체크하고, 질문 라운드를 거쳐 로드맵과 하위 작업 문서를 로컬에 씁니다(`docs/feature/<base>/<base>.md`와 `sub-tasks/NN. <제목>.md`). 그다음 트래커에 하위 작업을 만들지 묻고, 기본값은 만들지 않음입니다.
- **Phase C, 하위 작업 단위 구현**: 하위 작업 하나를 구현하고 커밋 전에 멈춰 확인받은 뒤 다음 작업을 보강합니다.
- 사실 조사는 에이전트가, 결정은 사람이 합니다. 기존 컴포넌트는 고치지 않고 대체하므로 롤백은 한 줄입니다.
- 이슈·하위 이슈·라벨 등 이슈 트래커(Jira, Linear 등) 쓰기는 로드맵 승인과 별개로, 매번 묻고 승인한 뒤에만 실행합니다.

---

## AI 워크플로우 설정 (이전)

1.6.0부터 `ai-workflow-init`, `ai-workflow-setup` 스킬은 이 플러그인에 없습니다. 두 스킬은 [ai-workflow-template](https://github.com/dopeboy0608/ai-workflow-template) 레포의 로컬 스킬 하나로 합쳤습니다. 템플릿으로 새 레포를 만들고 체크아웃한 뒤 `/ai-workflow-setup`을 실행합니다. 여기서 생성되는 `issue-start`는 큰 작업을 이 플러그인의 `feature-strategy`로 안내합니다.

---

## fowler-refactor

명시적으로 호출합니다:

```
/fowler-refactor                     # npx
/dopeboy0608-skills:fowler-refactor  # Claude 플러그인
```

**자동으로 트리거되지 않습니다.** "이거 정리해줘", "리팩터링해줘" 같은 요청으로는 시작되지 않으니 명시적으로 호출하세요.

1. **인터뷰** (`grill-me` 방식): 대상, 코드 악취, 제약조건이 명확해질 때까지 추천 답변과 함께 질문을 하나씩 합니다.
2. **패턴 매핑**: 파울러 카탈로그에서 적합한 패턴을 고릅니다 (Extract Function, Decompose Conditional, Split Phase, Replace Conditional with Lookup Table 등).
3. **제안서 리포트**: 코드를 수정하기 전에 Before/After 설계와 호환성 보증을 먼저 제시합니다.
4. **피드백 루프**: 명시적으로 승인한 뒤에만 코드를 적용합니다.
5. **안전한 적용**: 타입 체크와 린트를 실행하고, 수정된 파일에 포매터를 적용합니다.

모든 제안은 공개 시그니처·props·반환 타입, 기존 호출처, 런타임 동작을 보존합니다.

패턴 카탈로그: [한국어](https://github.com/dopeboy0608/skills/wiki/fowler-refactor-patterns) · [English](./skills/fowler-refactor/references/fowler-patterns.md)

> 기존 `dopeboy0608/fowler-refactor-skill`에서 옮겨오셨나요? 스킬 이름이 `fowler-refactor`로 바뀌어 명령어도 `/fowler-refactor`가 되었습니다. 이전 스킬은 `npx skills@latest remove fowler-refactor-skill`로 제거하세요.

## code-organizer

```
/code-organizer                     # npx
/dopeboy0608-skills:code-organizer  # Claude 플러그인
```

"import 순서 정리해줘", "훅 순서 정리해줘" 같은 요청으로도 실행됩니다.

- **Import**: 외부 패키지 → 앱 전역 인프라(router/store/API) → feature 모듈 → 공용 컴포넌트 → 상수/타입/에셋 순서입니다. 그룹은 프로젝트의 실제 경로 alias에 맞춰 매핑합니다. 이미 import 정렬 린트 규칙이 있으면 그 규칙을 따릅니다.
- **컴포넌트 내부**: router/store/context → 훅/쿼리 → state → ref → 공유 memo/핸들러 → `useLayoutEffect` → `useEffect` 순서입니다.
- 코드의 위치만 옮깁니다. 로직, named import 내부 순서, 기존 주석은 그대로 둡니다.

---

## 크레딧

- Martin Fowler, *Refactoring: Improving the Design of Existing Code (2nd Edition)*, Addison-Wesley, 2018 · [refactoring.com](https://refactoring.com/catalog/)
- 인터뷰 방식은 Matt Pocock의 [`/grill-me`](https://github.com/mattpocock/skills) (MIT)에서 영감을 받았습니다.

> 이 프로젝트는 독립적인 커뮤니티 도구이며, 마틴 파울러 또는 Pearson Education과 공식적인 제휴 관계가 없습니다.

## 라이선스

[MIT](./LICENSE) © YongKyu Kim
