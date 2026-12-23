<div align="center">

<img src="docs/images/cover.png" alt="파인루프" width="100%">

<br><br>

<h3>읽어서 아는 것에서, 설명할 수 있는 것으로</h3>

자료를 덮고 **내 말로 설명하면**, AI 짝꿍이 질문하며 이해를 도와줍니다.

<br>

![Next.js](https://img.shields.io/badge/Next.js_16-141416?style=flat-square&logo=nextdotjs)
![React](https://img.shields.io/badge/React_19-141416?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-141416?style=flat-square&logo=typescript)
![Supabase](https://img.shields.io/badge/Supabase-141416?style=flat-square&logo=supabase)
![Gemini](https://img.shields.io/badge/Gemini-141416?style=flat-square&logo=googlegemini)

[화면 보기](#-화면) · [작동 방식](#-이렇게-작동해요) · [시작하기](#-시작하기) · [협업 규칙](CONTRIBUTING.md)

</div>

<br>

## 💬 왜 만들었나요?

교재를 여러 번 읽으면 다 아는 것 같습니다. 그런데 책을 덮고 설명하려고 하면 말이 막힙니다. **읽어서 익숙한 것**과 **설명할 수 있는 것**은 다르기 때문입니다.

파인루프는 쉬운 말로 설명하며 빈틈을 찾는 **파인만 학습법**을 바탕으로 만들었습니다. 정답을 먼저 보여주는 대신, 내 설명에서 시작해 어디가 비어 있는지 스스로 찾게 합니다.

<br>

## 💡 이렇게 작동해요

| 단계 | 하는 일 | 설명 |
|:---:|---|---|
| 📄 **ADD** | 자료 등록 | PDF나 3,000자 이내의 텍스트에서 설명할 개념을 찾아요 |
| 🗣 **EXPLAIN** | 첫 설명 | 원문을 덮고 기억나는 대로 설명해요 |
| ❓ **ASK** | 꼬리질문 | AI가 내 답변에 맞춰 세 번 질문하고, 막히면 힌트를 줘요 |
| 🔎 **CHECK** | 근거 확인 | 질문을 마친 뒤 필요한 부분만 최대 3페이지까지 확인해요 |
| 🔁 **RETRY** | 다시 설명 | 근거를 닫고 처음부터 다시 설명해요 |
| ✅ **COMPARE** | 변화 확인 | 처음과 마지막 설명이 어떻게 달라졌는지 비교해요 |

<br>

## 📱 화면

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/images/upload.png" alt="자료 등록 화면"><br><b>자료 등록</b><br><sub>PDF를 올리거나<br>텍스트를 붙여넣어요</sub></td>
    <td align="center" width="33%"><img src="docs/images/home.png" alt="오늘 화면"><br><b>오늘</b><br><sub>오늘 설명할 카드와<br>이어서 할 카드를 봐요</sub></td>
    <td align="center" width="33%"><img src="docs/images/study.png" alt="설명하기 화면"><br><b>설명하기</b><br><sub>AI 짝꿍의 질문에<br>내 말로 답해요</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/result.png" alt="결과 화면"><br><b>결과</b><br><sub>사용한 힌트와 근거,<br>설명의 변화를 확인해요</sub></td>
    <td align="center"><img src="docs/images/detail.png" alt="카드 상세 화면"><br><b>카드 상세</b><br><sub>첫 설명부터 마지막 설명까지<br>기록이 남아요</sub></td>
    <td align="center"><img src="docs/images/records.png" alt="기록 화면"><br><b>기록</b><br><sub>주별 학습량과<br>학습한 날을 봐요</sub></td>
  </tr>
</table>

<sub>AI를 호출하지 않는 데모 모드에서 촬영한 화면입니다. 초기 디자인은 [디자인 시안](docs/design/README.md)에서 볼 수 있습니다.</sub>

<br>

## 🎯 누구에게 필요한가요?

| 이런 사람 | 이렇게 도와줘요 |
|---|---|
| 시험을 준비하는 학생 | 외운 것과 설명할 수 있는 것을 구분해요 |
| 발표나 면접을 앞둔 사람 | 내 말로 풀어 말하는 연습을 해요 |
| 혼자 공부하는 사람 | 질문해 줄 상대가 없어도 빈틈을 찾아요 |

<br>

## 🛠 기술 스택

```mermaid
flowchart LR
    U([사용자]) --> N["Next.js 화면·API<br/>Vercel"]
    N --> P["PDF 텍스트 추출<br/>PDF.js"]
    N -- "개념 분석·질문·평가" --> G["Gemini API"]
    N --> D[("PostgreSQL·파일 저장소<br/>Supabase")]
```

| 구분 | 기술 |
|---|---|
| Frontend | TypeScript, React 19, Next.js 16, Tailwind CSS 4 |
| Backend | Next.js Route Handlers, Zod, PDF.js |
| AI | Google Gemini API |
| Database | Supabase (PostgreSQL, Storage) |
| Deploy | Vercel |
| Test | Node.js Test Runner, PGlite, GitHub Actions |

AI 평가는 틀릴 수 있습니다. 인용문이 실제 원문에 있는지는 서버에서 검사하지만 판단의 정확도까지 보장하지는 않습니다. 실제 AI 학습을 선택하면 자료의 텍스트와 설명이 Google로 전송되므로, 개인정보가 있는 자료는 올리지 마세요.

<br>

## 🚀 시작하기

Node.js 24와 Supabase 프로젝트, Gemini API 키가 필요합니다. 환경변수와 DB 준비 방법은 [설정과 배포](docs/setup.md)에 있습니다.

```bash
npm install
cp .env.example .env.local   # 처음 한 번만 실행하고, 값을 채워 넣으세요
npm run check:setup          # Supabase 설정 확인
npm run dev                  # http://localhost:3000
```

<br>

## 🗺 개발 현황

- [x] 아이디 회원가입·로그인, 복구코드로 비밀번호 재설정
- [x] PDF·텍스트 등록, 개념 추출
- [x] 꼬리질문·힌트·근거 확인, 다시 설명하기
- [x] 처음과 마지막 설명 비교, 학습 기록
- [ ] 4.5MB가 넘는 PDF 업로드 (Vercel 요청 용량 제한)
- [ ] 스캔 PDF 글자 인식
- [ ] 음성으로 설명하기
- [ ] 복습 알림

<br>

## 📚 문서

| 문서 | 내용 |
|---|---|
| [협업 규칙](CONTRIBUTING.md) | 브랜치, 커밋, PR 규칙 |
| [설정과 배포](docs/setup.md) | 환경변수, Supabase, Vercel, 명령어, 폴더 구조 |
| [기술 문서](docs/technical.md) | 접근 제어, 계정, 데모 모드, Gemini 연결, API |
| [디자인 시안](docs/design/README.md) | 초기 화면 디자인 |
| [로그인 검증 기록](docs/issues/14-auth-validation.md) | 가입·로그인 문제 재현과 확인 결과 |
| [오류 진단 기록](docs/issues/15-error-diagnostics.md) | 오류 번호로 원인을 찾는 방법 |
