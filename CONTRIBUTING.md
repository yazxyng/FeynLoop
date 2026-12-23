# 협업 규칙

FeynLoop에서 함께 작업할 때 지키는 브랜치·커밋·PR 규칙입니다. 실행 방법은 [README](README.md)를 참고하세요.

## 브랜치 규칙

- `main`은 병합된 코드를 관리하는 기준 브랜치입니다. 작업은 별도 브랜치에서 진행하고 PR로 병합합니다.
- 브랜치 이름은 `<유형>/<영문-kebab-case-설명>` 형식으로 작성합니다. 도구 이름을 접두사로 사용하지 않습니다.
- 하나의 브랜치는 하나의 목적을 다룹니다. 이슈가 있다면 설명 앞에 번호를 붙일 수 있습니다 (예: `fix/42-pdf-upload-validation`).

| 유형 | 용도 | 예시 |
| --- | --- | --- |
| `feat` | 새 기능 | `feat/feynloop-mvp` |
| `fix` | 오류 수정 | `fix/session-resume` |
| `docs` | 문서 변경 | `docs/setup-guide` |
| `refactor` | 동작을 유지하는 코드 개선 | `refactor/study-state` |
| `test` | 테스트 추가·개선 | `test/pdf-validation` |
| `chore` | 의존성·도구·설정 관리 | `chore/update-dependencies` |

## 커밋 규칙

- 커밋 제목은 `<유형>(선택 범위): <변경 내용>` 형식으로 작성합니다. 유형은 위 표의 값을 사용하고, 제목은 한국어 또는 영어로 변경 내용을 구체적으로 적습니다.
- 제목은 가능한 72자 이내로 작성하고 끝에 마침표를 붙이지 않습니다.
- 하나의 커밋에는 하나의 목적에 해당하는 변경을 담습니다. 이유나 주의점이 필요하면 제목 다음에 빈 줄을 두고 본문에 작성합니다.
- 예시: `feat(study): 질문과 재설명 학습 흐름 구현`, `fix(pdf): 잘못된 PDF 파일 업로드 차단`, `docs: 환경변수 설정 방법 추가`.
- 비밀 키, `.env.local`, 사용자 PDF, 빌드 결과물과 `node_modules`는 커밋하지 않습니다. 환경변수 이름과 빈 예시는 `.env.example`에서 관리합니다.

## PR 규칙

- PR에는 변경 내용, 검증 결과, 추가 설정이나 남은 제한 사항을 적습니다. 코드 변경 시 `npm run typecheck`, `npm test`, `npm run build`를 확인하고, 실행하지 못한 검증은 PR에 명시합니다.
- PR 본문 양식은 [PR 템플릿](.github/pull_request_template.md)에서 관리합니다. 템플릿이 기본 브랜치에 병합되면 GitHub에서 새 PR을 만들 때 자동으로 채워집니다. 실제 완료한 검증만 체크하고, 해당하지 않는 항목은 삭제합니다.
