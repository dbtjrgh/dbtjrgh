<div align="center">
<img width="800px" src="./Seokho%20Logo.gif"/>

<h2>유석호, 검증 도구를 만드는 개발자</h2>

<b>찾은 버그가 다시 나오지 않게 검사 도구를 만들어 막습니다.</b><br/>
Unity와 C#으로 게임 클라이언트를 만든 경험과 현업에서 직접 만든 검증, 자동화 도구를 바탕으로<br/>
게임 QA와 테스트 자동화 엔지니어를 지향합니다.

</div>

---

### 지금 하는 일

- 에듀테크 회사에서 콘텐츠 개발을 맡아 학습 콘텐츠(인터랙티브 액티비티)를 TypeScript와 PixiJS로 만들고 있습니다.
  7개월 동안 **406개**를 개발했고, 9호부터는 한 호의 사내 몫 79개를 모두 맡아 빠를 때는 16일 만에 끝냈습니다.
- 반복 제작을 자동화하는 데스크톱 앱을 혼자 설계, 구현, 배포해 실제 제작에 쓰고 있습니다.
  AI(Claude Code)가 쓴 코드는 타입 검사에서 걸러지고, 개발 완료 액티비티 857개를 스펙 검사에 다시 넣는 점검으로 **결함 9개**를 찾았습니다.
- 기초학력 콘텐츠 차시 제작에서는 AI 작업자 여러 개에 일을 나눠 맡기고, 직접 만든 현황판과 점검기로 진행과 결과를 확인합니다.

### 검증하는 방식

| | |
|---|---|
| **테스트 설계** | 기능 리스크, 사용 빈도, 조건 분기로 범위를 정하고, 정상 흐름과 네거티브 케이스를 함께 설계 |
| **재현 가능한 리포트** | 재현 절차와 환경을 남기고, 플레이 흐름을 깨는지를 기준으로 심각도를 판단 |
| **E2E 자동화** | Playwright로 납품 빌드를 띄워 기기 크기 셋에서 끝까지 플레이하고, 연타, 깨진 저장값, 예전 저장값 같은 경계와 회귀를 테스트로 고정 |
| **회귀를 도구로** | 개발 완료 액티비티 857개를 스펙 검사에 다시 넣는 점검(2026-10 기준 통과 802, 결함 9), 완성본을 다시 만들어 글자까지 비교하는 재현 검사 |
| **흔들리는 대상 고정** | AI 응답을 녹음해 다시 재생하는 방식으로, AI가 다르게 답한 경우와 도구가 망가진 경우를 나눠 측정 |
| **함정 기록** | 개발하며 밟은 함정 99개를 기록해 다음 작업 전에 먼저 읽게 함 |

### 대표 프로젝트

| 프로젝트 | 무엇 | 기술 |
|---|---|---|
| [**activity-forge**](https://github.com/dbtjrgh/activity-forge) | 학습 액티비티 양산 자동화 데스크톱 앱. AI가 쓴 코드를 타입 검사가 막고 3회까지 재시도, 완성본 857개 점검으로 결함 9개 발견, figma 화면 해석, 자체 업데이트 배포 | Electron, TypeScript, React, Claude Code |
| [**kice-course-pipeline**](https://github.com/dbtjrgh/kice-course-pipeline) | KICE 기초학력 콘텐츠 차시 양산 게이트 파이프라인. 사람 판단이 필요한 곳에서만 멈추는 작업 순서, 미리보기를 직접 눌러 보는 점검기 10개(막힘, 오답 흐림, Figma 픽셀 대조, 받아쓰기 대조 등), 같은 실수 53유형을 장치로 막는 표, AI 작업자 현황판 | Node.js, TypeScript, Playwright, Claude Code |
| [**hospital-social-story**](https://github.com/dbtjrgh/hospital-social-story) | 발달장애인 병원 검사 연습 화면과 병원용 잠금 편집기. 연습 9종, 병원이 사진과 영상과 소리만 바꿔 쓰는 설치형 편집기, Playwright 시험 79개(폰, 아이폰 크기 포함) | Electron, JavaScript, Playwright |
| [**device-qa-board**](https://github.com/dbtjrgh/device-qa-board) | 학습 액티비티 648개를 태블릿과 전자칠판 실기기에서 검수한 기록 도구. 기기별 문제 기록, 같은 모듈 판단으로 검수 범위 줄이기, 같은 기록으로 현황 화면과 A4 PDF 보고서 만들기 | JavaScript, Cloudflare Workers, D1 |
| [**Limbus Company 로비 테스트**](https://broadleaf-cone-10f.notion.site/46ad3026dd6f41819442a1331edf6bee) | 개인 연습으로 v1.102.0 업데이트 로비를 PC 라이브 서버에서 7개 영역 206케이스로 테스트, Pass 193, Fail 2, Not Test 11 (2026.04) | QA, TC |
| [**샷건킹 모작 TC**](https://broadleaf-cone-10f.notion.site/46ad3026dd6f41819442a1331edf6bee) | 직접 만든 샷건킹 모작의 로비, 튜토리얼, 전투 테스트 케이스 설계와 버그 리포트(튜토리얼 중 입력 제한 누락 등) | QA, TC |
| [**Shotgun-King**](https://github.com/dbtjrgh/Shotgun-King) | 샷건킹 3D 모작, 1인 개발 | Unity, C# |
| [**HAUNTED-HOUSE**](https://github.com/dbtjrgh/HAUNTED-HOUSE) | 파스모포비아 모작, 4인 협동 호러, 팀 프로젝트 | Unity, C# |
| [**The_Light_Brigade**](https://github.com/dbtjrgh/The_Light_Brigade) | VR FPS 로그라이크 모작, 팀 프로젝트 | Unity VR, C# |
| [**Console-Miniature**](https://github.com/dbtjrgh/Console-Miniature) | C++ 콘솔 미니게임 모음 | C++ |

<h3 align="center">Tech Stack</h3>
<div align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />&nbsp
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/PixiJS-E72264?style=for-the-badge&logoColor=white" />&nbsp
  <br/>
  <img src="https://img.shields.io/badge/Unity-000000?style=for-the-badge&logo=unity&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />&nbsp
  <br/>
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Notion-F3F3F3?style=for-the-badge&logo=notion&logoColor=black" />&nbsp
</div>

<div align="center">
<br/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=dbtjrgh&layout=compact" />
</div>

<h3 align="center">Contact</h3>
<div align="center">
  <a href="mailto:dbtjrgh0522@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>&nbsp
  <a href="https://broadleaf-cone-10f.notion.site/46ad3026dd6f41819442a1331edf6bee"><img src="https://img.shields.io/badge/Portfolio-Notion-000000?style=for-the-badge&logo=notion&logoColor=white"/></a>&nbsp
  <a href="https://www.instagram.com/dbtjrgh"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white"/></a>
</div>
