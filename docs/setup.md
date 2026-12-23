# 설정과 배포

환경변수, Supabase, Vercel 설정 순서와 명령어를 정리합니다. 빠른 실행 방법은 [README](../README.md)를 참고하세요.

## 환경변수

`.env.local`에 넣습니다. 이 파일은 Git에 올라가지 않습니다.

| 이름 | 필수 | 설명 |
| --- | --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | 예 | Supabase 프로젝트 주소 |
| `SUPABASE_SECRET_KEY` | 예 | Supabase 서버 전용 키. 외부에 공개하면 안 됩니다. |
| `GEMINI_API_KEY` | 실제 AI 사용 시 | [Google AI Studio](https://aistudio.google.com/apikey)에서 발급한 키. 외부에 공개하면 안 됩니다. |
| `GEMINI_MODEL` | 아니요 | 기본값 `gemini-3.1-flash-lite` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | 아니요 | 이전 이메일 계정의 기록을 가져올 때만 사용 |
| `ALLOW_DEMO` | 아니요 | 비로그인 데모 허용 여부. Vercel에서는 `false` |

## Supabase 준비

1. Supabase SQL Editor에서 [`supabase/schema.sql`](../supabase/schema.sql)을 실행합니다.
2. 이어서 [`supabase/setup-accounts.sql`](../supabase/setup-accounts.sql)을 실행합니다.
3. 아래 명령으로 테이블·함수·PDF 저장소를 확인합니다. 데이터를 바꾸거나 AI를 호출하지 않습니다.

```sh
npm run check:setup
```

## Vercel에 배포하기

1. [Vercel](https://vercel.com/new)에서 이 GitHub 저장소를 가져옵니다.
2. 위 환경변수를 등록하고 `ALLOW_DEMO`는 `false`로 설정합니다.
3. 프로젝트 설정에서 시스템 환경변수 접근이 켜져 있는지 확인합니다. 접속자별 로그인 제한에 `VERCEL=1`이 필요합니다.
4. 배포한 뒤 회원가입, 로그인, PDF 등록을 확인합니다.

함수 실행 위치는 [`vercel.json`](../vercel.json)에서 도쿄(`hnd1`)로 지정합니다. Supabase 지역이 다르면 가까운 곳으로 바꾸세요.

**운영할 때 알아둘 점**

- Vercel은 요청당 4.5MB까지만 받으므로, 앱의 PDF 제한(20MB)보다 작은 파일도 거부될 수 있습니다.
- Supabase 무료 프로젝트는 약 7일간 사용이 적으면 자동으로 정지됩니다. 로그인이 갑자기 안 되면 프로젝트 상태부터 확인하세요.

## 명령어

| 명령 | 하는 일 |
| --- | --- |
| `npm run dev` | 개발 서버 실행 |
| `npm run build` | 운영용 빌드 |
| `npm start` | 빌드한 앱 실행 |
| `npm run typecheck` | 타입 검사 |
| `npm test` | 테스트 실행 |
| `npm run test:built-pdf` | 빌드한 서버에서 PDF 업로드 확인 (`npm run build` 후 실행) |
| `npm run check:setup` | Supabase 설정과 Gemini 키 존재 여부 확인 |

## 폴더 구조

```text
src/app            화면 경로와 API
src/components     화면 구성 요소
src/lib            공용 로직과 타입
src/lib/server     인증, 저장소, 학습 단계, AI 평가 (서버 전용)
supabase           DB 설정 SQL
tests              자동 테스트
docs               기술 문서와 이슈 검증 기록
```
