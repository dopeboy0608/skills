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

## AI 워크플로우 설정

1.6.0부터 프로젝트 설정 스킬은 이 플러그인에 없습니다. 같은 작성자의 별도 저장소 `ai-workflow-template`의 로컬 스킬 하나로 옮겼습니다.

## 크레딧

- Martin Fowler, *Refactoring (2nd Edition)*, Addison-Wesley, 2018.
- 인터뷰 방식은 Matt Pocock의 `grill-me`(MIT)에서 착안했습니다.

> 이 프로젝트는 독립적인 커뮤니티 도구이며 Martin Fowler 또는 Pearson Education과 관련이 없습니다.

## 라이선스

[MIT](./LICENSE) © YongKyu Kim
