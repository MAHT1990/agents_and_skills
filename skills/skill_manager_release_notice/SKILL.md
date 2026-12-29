---
name: skill_manager_release_notice
description: 클라비 매니저(Clavi Manager) 정식 버전의 업데이트 공지(릴리스 노트)를 사용자 공지 양식으로 작성하고 GitHub 릴리스 본문에 반영하는 스킬. case1. 매니저 「릴리스 노트 · 릴리즈노트 · 업데이트 공지」 작성 요청. case2. 매니저 정식 버전 게시 직후 공지가 필요한 경우. case3. 매니저 릴리스 본문을 공지 양식으로 다시 쓰라는 요청.
---

# Goal
> 매니저 정식 버전에 포함된 변경 가운데 사용자에게 보이는 변경만 골라, 학원 원장 · 강사 · 조교가 읽는 공지로 작성한다. 공지는 서비스 사용자에게 바로 전달되므로 보고 · 기획서 문체를 쓰지 않는다.

# Variables
- $$version: 정식 버전 (필수, 예: 1.2.23)
- $$sources: 포함 PR 번호 목록 (선택, 기본: 실측)
  - 미제공 시 online-class-clients 의 `git log --first-parent <직전 정식 태그 커밋>..<정식 빌드 커밋>` 으로 수집
- $$publish: GitHub 릴리스 본문 반영 여부 (선택, 기본: 예)
  - 예: online-class-publish 의 `v$$version` 본문에 반영
  - 아니오: 공지 본문만 출력

# References
- $$notice_form = "./references/notice_form.md"
  - Step 3 작성 · Step 4 검사 시 로드

# Action
## Rules
- 대상은 매니저(src/apps/electron) 공지 한정
  - 학생 앱(클라비) 공지 요청 → 이 스킬을 적용하지 않고 Human 에게 보고
- 공지 양식 · 문체 · 금지 목록의 정본은 `$$notice_form`
- 공지 본문은 Human 확인 뒤에만 릴리스에 반영
- 릴리스의 게시 상태(Latest · Draft · Pre-release)는 변경하지 않음

## Step 0. 변수 수집
- `$$version` 확보
- `$$sources` 미제공 시 Step 1 의 실측으로 진행함을 고지

## Step 1. 변경 수집
> 포함 PR 에서 사용자에게 보이는 변경만 고른다.

- 포함 PR 의 제목 · 본문 · 변경 파일 확인 (`gh pr view` · `gh pr diff --name-only`)
- PR 본문의 run ID 가 있으면 기획서 레포지토리의 `engine/loop/runs/<run ID>/NOTES.md` · ORDER.yaml 의 what 확인
- 화면 문구는 매니저 소스의 실제 문구로 확인 (grep)
- 제외 대상
  - 버전 PR (`매니저 버전 x → y`)
  - 동작 변화가 없는 내부 정리 · 리팩토링 · 주석 · 문서
  - 다른 버전에 이미 공지된 변경

## Step 2. 대상 역할 판정
> 변경마다 기능을 쓰는 역할을 정한다.

- 근거: 기획서 화면 · 기능 문서의 권한, 서버 API 의 역할 제한
- 표기: `[원장/강사/조교]` · `[강사/조교]` 등 사용하는 역할만 `/` 로 나열
- 같은 화면 · 같은 역할의 변경은 한 ■ 절로 묶음

## Step 3. 공지 작성 (Human Confirm Required)
> `$$notice_form` 의 양식으로 공지 본문을 작성한다.

- 💡 주요 업데이트: 절마다 한 줄 요지
- 상세 내용: ■ 절 → 번호 소제목 → 하이픈 항목
- 항목은 사용자가 화면에서 보는 결과와 할 수 있는 일로 기술
- 초안을 코드 블록으로 Human 에게 제시하고 확인받음

## Step 4. 검사
- 이상 문자 · 한글 깨짐 검사 (python 문자 범위 검사 · 허용: ASCII · 한글 · 💡 · ■ · 「」)
- 금지 목록(`$$notice_form` 3 절) grep 0 건
- 화면 문구가 소스의 실제 문구와 일치
- 버전 표기가 제목 · 릴리스 태그와 일치

## Step 5. 릴리스 반영 ($$publish = 예)
- `gh release view v$$version -R CrowsGear/online-class-publish --json body,isDraft` 로 현재 본문 저장
- 본문의 `<!-- Add release notes here -->` 또는 기존 `### Features & Changes` 절의 내용을 공지 본문으로 교체
  - 다른 절(Build Information · Installation · Known Issues · Security)은 유지
- `gh release edit v$$version -R CrowsGear/online-class-publish --notes-file <파일>` 로 반영
  - `--draft` · `--latest` 인자는 사용하지 않음
- 반영 뒤 본문 재조회로 Features & Changes 절 확인

# Error Handling
- `v$$version` 릴리스 없음 → 반영하지 않고 Human 에게 보고, 공지 본문만 출력
- 초안 표지와 Features & Changes 절이 모두 없음 → 반영하지 않고 본문 구조를 Human 에게 보고
- 사용자에게 보이는 변경 0 건 → 공지를 작성하지 않고 제외 사유 목록을 보고
- 대상 역할의 근거 부재 → 추정 역할과 근거 부재를 Human 에게 보고하고 확인받음

# Output
- Step 1. 포함 PR 과 공지 대상 · 제외 판정 표
- Step 3. 공지 본문 (코드 블록)
- Step 4. 검사 결과 (이상 문자 · 금지 목록 · 문구 대조)
- Step 5. 릴리스 URL · 게시 상태 · 반영한 절
