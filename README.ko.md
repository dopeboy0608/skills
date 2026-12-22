# dopeboy skills

> 🇺🇸 [English README](./README.md)

기능 설계, 코드 리팩터링, 정렬을 위한 AI 에이전트 스킬 모음입니다. Claude Code와 스킬 폴더를 읽는 다른 에이전트에서 사용할 수 있습니다.

| 스킬 | 설명 |
| --- | --- |
| [`feature-analysis`](./skills/feature-analysis/SKILL.md) | **기획 리뷰 전에** 피처를 사전 분석합니다. 정책 문서와 Figma를 읽고 문서 간 어긋남과 기존 코드 정책과의 충돌을 목록화해 아티팩트 하나로 냅니다. |
| [`feature-strategy`](./skills/feature-strategy/SKILL.md) | 큰 피처를 "큰 흐름 먼저, 상세는 점진적으로" 구현합니다. 요구사항 → 하위 작업 로드맵 → 하위 작업별 구현이며 **커밋 전마다 사람이 확인**합니다. |
| [`fowler-refactor`](./skills/fowler-refactor/SKILL.md) | 마틴 파울러의 리팩터링 카탈로그를 적용합니다. 인터뷰 → 제안 → 승인 후 적용이며 **기존 호출처에 Breaking Change가 없습니다.** |
| [`code-organizer`](./skills/code-organizer/SKILL.md) | React/TypeScript 코드의 import와 훅·상태·이펙트 선언을 **로직 변경 없이** 정렬합니다. |

## 시작하기

플러그인 이름은 `dopeboy0608-skills`입니다. 설치·업데이트·제거 방법은 저장소 위키의 "Install-ko" 페이지에, 개발 안내는 "Development-ko" 페이지에 있습니다. 스킬별 한국어 문서도 위키에 있습니다.

## 사용 방법

`feature-analysis`, `feature-strategy`, `fowler-refactor`는 이름으로 직접 호출할 때만 실행됩니다. `code-organizer`는 import 정리나 훅 순서 정리를 요청해도 실행됩니다.

## 사용 예시

꺾쇠괄호 부분은 자신의 링크나 이름으로 바꿉니다.

- **기획 리뷰 전:** `/dopeboy0608-skills:feature-analysis <정책 문서 링크> <Figma 링크>` — 문서 간 어긋남, 회의에서 정할 질문, 클릭형 데모를 한 페이지로 냅니다.
- **큰 피처:** `/dopeboy0608-skills:feature-strategy <스토리 키 또는 요구사항 메모>` — 요구사항과 하위 작업 로드맵을 쓰고, 하위 작업을 하나씩 구현하며 커밋 전마다 확인을 기다립니다.
- **리팩터링:** `/dopeboy0608-skills:fowler-refactor` 뒤에 파일과 불편한 점을 적습니다. 몇 가지를 묻고 Before/After 제안을 한 뒤, 승인해야 코드를 바꿉니다.
- **컴포넌트 정리:** "이 컴포넌트의 import와 훅 순서를 정리해줘"라고 하면 `code-organizer`가 로직을 바꾸지 않고 순서만 옮깁니다.

## 데이터와 개인정보

이 플러그인은 Markdown 지시문으로만 이루어져 있습니다. 훅, 스크립트, MCP 서버, 자체 서비스가 없고 작성자에게 전달되는 데이터가 없습니다. 스킬은 에이전트가 이미 가진 도구로 사용자가 준 파일과 링크를 읽습니다.

## 지원

문제나 보안 관련 사항은 이 저장소의 Issues 탭에 남겨 주세요.

## AI 워크플로우 설정

1.6.0부터 프로젝트 설정 스킬은 이 플러그인에 없습니다. 같은 작성자의 별도 저장소 `ai-workflow-template`의 로컬 스킬 하나로 옮겼습니다.

## 크레딧

- Martin Fowler, *Refactoring (2nd Edition)*, Addison-Wesley, 2018.
- 인터뷰 방식은 Matt Pocock의 `grill-me`(MIT)에서 착안했습니다.

> 이 프로젝트는 독립적인 커뮤니티 도구이며 Martin Fowler 또는 Pearson Education과 관련이 없습니다.

## 라이선스

[MIT](./LICENSE) © YongKyu Kim
