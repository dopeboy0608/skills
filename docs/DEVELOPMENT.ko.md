# 개발 가이드

이 레포의 스킬을 수정하고 테스트하는 방법입니다. 이 레포가 `ai-workflow-init`, `ai-workflow-setup`의 **원본(single source of truth)** 이며 외부 템플릿 레포는 쓰지 않습니다. English: [DEVELOPMENT.md](./DEVELOPMENT.md).

## 구조

- `plugins/dopeboy0608-skills/` — 플러그인 본체: `.claude-plugin/plugin.json`(매니페스트와 버전), `skills/<이름>/SKILL.md`와 영문 참고 문서. 이 폴더만 플러그인 소스(`marketplace.json`이 가리킴)이므로 디렉터리 심사도 이 폴더만 읽습니다. 작게 유지하고 문서·번역·CI는 넣지 않습니다.
- `docs/ko/skills/<이름>/SKILL.ko.md` — 각 스킬의 한국어 번역본(사람용, 실행 시 로드되지 않음).
- `plugins/dopeboy0608-skills/skills/ai-workflow-init/references/` — 템플릿과 조각(`core/`, `strategies/`, `trackers/`, `project-skills/`). **선택한** 옵션의 조각만 생성 파일에 영향을 줄 수 있습니다.
- `plugins/dopeboy0608-skills/skills/ai-workflow-setup/references/` — 스캐폴드, 품질 도구, CI, 전략별 훅.
- `.claude-plugin/marketplace.json` — 마켓플레이스 항목. `source`가 위 플러그인 폴더를 가리킵니다.

## 샌드박스 팩으로 테스트

로컬 테스트 팩은 **유지보수용 테스트 전략으로 계속 남겨 둡니다.** 플러그인을 설치하지 않고 백지 프로젝트에서 스킬을 돌려 볼 수 있습니다. `_sandbox-pack/` 자체는 생성물이라 git에서 제외합니다. 레포 루트에서 다음으로 재생성합니다.

```bash
rm -rf _sandbox-pack/.claude/skills
mkdir -p _sandbox-pack/.claude/skills
cp -R plugins/dopeboy0608-skills/skills/ai-workflow-init plugins/dopeboy0608-skills/skills/ai-workflow-setup plugins/dopeboy0608-skills/skills/feature-strategy plugins/dopeboy0608-skills/skills/feature-analysis _sandbox-pack/.claude/skills/
# 처음 한 번만: 아래 사용법을 _sandbox-pack/README.txt로 적어 두면 편합니다
```

```bash
mkdir ~/tmp/aiw-test && cd ~/tmp/aiw-test && git init
cp -R <repo>/_sandbox-pack/.claude .           # 매번 빈 디렉터리에서
# 여기서 새 Claude Code 세션을 열고 /ai-workflow-init, /ai-workflow-setup 실행
```

`plugins/dopeboy0608-skills/skills/` 아래를 수정할 때마다 재생성 명령을 다시 실행하고, 시나리오마다 새 디렉터리를 쓰세요(재실행도 하나의 시나리오입니다).

플러그인 설치 경로를 확인하려면 로컬 마켓플레이스나 `claude --plugin-dir <repo>/plugins/dopeboy0608-skills`로 네임스페이스 명령(`/dopeboy0608-skills:ai-workflow-init`)이 동작하는지 봅니다.

## 시나리오 체크리스트 (PR 설명에 복사)

프론트엔드가 지원 중심이며 백엔드·풀스택은 가능한 범위의 지원이라 병합 조건이 아닙니다.

- [ ] 전략: `feature-strategy` / `speckit` / 없음 — 프론트엔드 전용 스택에는 "없음"을 제시하지 않음
- [ ] 트래커: GitHub / 없음 / 기타 — 선택하지 않은 것의 흔적이 `CLAUDE.md`, `issue-start`, setup 출력에 없음
- [ ] 문서 언어: English / 한국어 (제목과 `issue-start`가 선택을 따름)
- [ ] 초기화된 프로젝트에서 `/ai-workflow-init` 재실행 (인터뷰 반복 없음, 덮어쓰기 없음)
- [ ] 미리보기와 setup 각 승인에서 거절 (아무것도 쓰거나 실행하지 않음)
- [ ] `/ai-workflow-setup` 순서: 생성기 → 설치 → 품질 도구 → CI → 디렉터리 → 도구
- [ ] 생성 파일에 `{{슬롯}}` 잔여물 없음
- [ ] `SKILL.md`와 `SKILL.ko.md` 일치, 테스트 전에 샌드박스 팩을 재동기화함
- [ ] 아래 규칙에 맞게 `plugin.json` 버전을 올림

## 구조 검증

CI(`.github/workflows/validate.yml`)가 `plugin.json`, `marketplace.json`이 `plugins/dopeboy0608-skills`를 가리키는지, 플러그인 폴더에 `.ko.md`가 없고 텍스트가 280KB 미만인지, 등록된 모든 스킬의 `SKILL.md`와 `docs/ko/skills/<이름>/SKILL.ko.md` 존재와 frontmatter `name`(폴더명과 일치)·`description`, 매니페스트에 빠진 스킬 폴더, `ai-workflow-init`의 마커 버전과 플러그인 버전 일치, `marketplace.json`의 버전·플러그인 이름과 `plugin.json`의 일치, 두 README에 모든 스킬이 있는지, `SKILL.ko.md`에 frontmatter가 있으면 그 `name`이 폴더명과 일치하는지(frontmatter가 없는 한글판은 허용), `_sandbox-pack` 미추적 여부, 디렉터리 심사가 검사하지 못하는 이미지·폰트·스크립트·압축 파일이 저장소에 없는지(`plugin.json`의 `icon` 포함)를 모든 PR과 `master` 푸시에서 확인하며, 시나리오 체크리스트는 이 가이드에 있고 PR 템플릿이 이를 가리킵니다. 로컬에서 같은 검증을 하려면 그 워크플로 파일의 `run:` 단계를 레포 루트에서 그대로 실행하세요.

## 버전 규칙

- 기존 스킬 수정(`SKILL.md`, `references/` 내용) → **패치**.
- 새 스킬 추가 → **마이너**. 새 스킬의 첫 퍼블리시 기간의 수정은 추가와 같은 개념으로 봅니다.
- 대격변 → **메이저**, 메인테이너가 PR에서 별도로 요청할 때만.
- 문서·스크립트·CI만 변경 → 버전 변경 없음.

생성되는 `CLAUDE.md`의 마커(`<!-- ai-workflow: version=… -->`)에는 만든 스킬의 버전이 들어가므로, 스킬 내용이 바뀌면 `plugin.json`과 같게 유지하세요.
