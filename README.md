## InwooLeeme's Github
<br/>

![header](https://capsule-render.vercel.app/api?type=waving&color=gradient&height=250&section=header&text=InwooLeeme&fontSize=80&desc=AI%20Agents%20·%20Algorithms&descAlignY=65&descSize=22)

<br/>

문제를 풀고, 만들고, 기록합니다. | [Blog](https://inwooleeme.vercel.app/) · [solved.ac](https://solved.ac/inwooleeme)

## Education

- ### 전북대학교 <sup>2019.03 – 2026.08</sup>

  *소프트웨어공학과 학사 졸업*

- ### SK SKALA 4기 <sup>2026.07 – 2026.12</sup>

  *교육생 (수료)*

## Activity

- ### JBNUPC 출제·운영, 전북대학교 <sup>2024 – 2026</sup>

  *problem setter · ALPS, SW중심대학사업단 TA*

  - 2026 — 대회 출제 및 운영 (2026.05.09 개최)
  - 2025 — F. 성범이의 검증 시험에 답하라! 출제
  - 2024 — A. 강아지 산책 / E. 문자열을 다루는 문제가 문제다 출제

- ### SKOJ, SKALA 온라인 저지 <sup>2026</sup>

  *problem setter* | [SKOJ's site](https://skoj.site/)

  - SKALA 교육생 대상 채점 사이트에 약 350문제 출제
  - 문제 기획·지문 작성·정답 코드 구현·테스트 데이터 제작·검수 담당

- ### ALPS 알고리즘 동아리, 전북대학교 <sup>2024.03 – 2025.12</sup>

  *member* | [ALPS's site](https://sites.google.com/view/jbnu-alps/alps)

  - 주간 문제 풀이 스터디 참여 및 풀이 공유
  - ICPC·UCPC 대회 참가

## Projects

- ### TMI, 회전기계 설비 모니터링·AI 고장 진단 <sup>2026.10 – 2026.12</sup>

  *6주·6인 팀 프로젝트, 센서 데이터 파이프라인·Infra/DevOps·FE 담당* | 비공개 레포

  - 설비 20대·센서 135개의 1초 값과 고장 모양 8종을 재현하는 데이터 생성기 개발 (FastAPI · PostgreSQL · Redis)
  - GitHub Actions 기반 AWS EKS 자동 배포 구축, 테스트 병렬화로 백엔드 CI **9분 14초 → 6분 37초**
  - 대시보드·설비 현황·AI 진단·정비 보고서 화면 개발 (React · TypeScript)
  - Kafka로 데이터 생성과 처리를 분리하고, 연결이 끊기면 디스크에 보관했다가 순서대로 재전송

- ### MCP Assistant <sup>2025.03 – 2025.06</sup>

  *MCP 서버·AI 에이전트 개발, 논문 작성* | [Source Code](https://github.com/InwooLeeme/mcp-assistant) · [Paper](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12288718)

  - 음성 명령으로 음악 재생·PC 애플리케이션 실행을 수행하는 개인 비서 (AutoGen · MCP · FastAPI · React · Electron)
  - LLM이 실행용 파이썬 코드를 만들던 단계를 없애고 더 가벼운 모델로 교체해 응답 시간 **약 5초 → 2초**

- ### Incident Response Agent <sup>2026.10</sup>

  *개인 프로젝트, 근거 검색과 답변 검증 개선* | [Source Code](https://github.com/InwooLeeme/ai_mini_project)

  - 모니터링 수치와 장애 대응 매뉴얼을 근거로 원인을 진단하는 에이전트 (LangGraph · MCP · FastAPI · LangSmith)
  - 키워드 일치 방식의 매뉴얼 선택을 임베딩 검색과 모델 판정을 결합한 RAG로 교체
  - 답변의 수치는 코드로, 의미는 별도 모델로 검증하고 통과하지 못하면 확인된 수치만 안내

- ### Molecular Toxicity Prediction

  *6인 팀 프로젝트, 모델링 담당*

  - 분자 특성·모델 비교 실험 (Random Forest · ExtraTrees · XGBoost · LightGBM), 최종 학습·예측 노트북 구현
  - 분자 골격을 고려한 학습·검증 데이터 분리로 데이터 누수 점검
  - Random Forest·ExtraTrees 앙상블로 **F1 0.8381**

- ### NASDAQ Pattern Chart

  *frontend developer* | [Source Code](https://github.com/InwooLeeme/database-nasdaq)

  - 나스닥 주가 데이터 차트 시각화, React 기반 프론트엔드·UI 개발

- ### InwooLeeme.dev

  *개인 기술 블로그* | [Visit Blog](https://inwooleeme.vercel.app/)

  - 알고리즘 풀이와 개발 경험을 기록하는 Next.js 블로그

## Research

- ### MCP 기반 PC용 개인 음성 비서 시스템 구축 방안 <sup>2025.06</sup>

  *한국정보기술학회 2025 하계종합학술대회 및 대학생논문경진대회* | [Read Paper](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12288718)

  - 우수논문상(동상) 수상
  - MCP 서버·AI 에이전트 구현 및 논문 작성

## Algorithm
[![Solved.ac Profile](http://mazassumnida.wtf/api/v2/generate_badge?boj=inwooleeme)](https://solved.ac/inwooleeme/)

<details>
<summary>UCPC 예선 기록</summary>

| 연도 | 순위 |
| :---: | :---: |
| 2025 | 135위 |
| 2024 | 132위 |
| 2022 | 240위 |

</details>

## Awards

| 수상일자 | 대회 및 활동명 | 수여 기관 | 수상 |
| :--- | :--- | :--- | :--- |
| **2025.10.20** | 2025 전북대 ICPC 경시대회 | 전북대 공과대학 | 🥇 금상 |
| **2025.06.13** | 한국정보기술학회 대학생 논문경진대회 | 한국정보기술학회 | 🥉 우수논문상 (동상) |
| **2024.11.13** | 2024 전북대 ICPC 경시대회 | 전북대 공과대학 | 🥇 금상 |
| **2024.10.11** | 제7회 SW프로그래밍 경진대회 (호남·제주권) | 전남대·군산대·순천대·전북대 SW중심대학사업단 | 🎖️ 장려상 |

## Certificates

| 취득일 | 자격증 | 발급 기관 |
| :--- | :--- | :--- |
| **2026.12** | SQL 개발자 (SQLD) | 한국데이터산업진흥원 |
| **2026.03** | 데이터분석 준전문가 (ADsP) | 한국데이터산업진흥원 |
| **2025.12** | 정보처리기사 | 한국산업인력공단 |
| **2025.10** | 한국사능력검정시험 1급 | 국사편찬위원회 |

## Tech Stack

| 분야 | 기술 |
| :--- | :--- |
| **Languages** | <img src="https://skillicons.dev/icons?i=cpp,py,ts,js" height="36" alt="C++, Python, TypeScript, JavaScript" /> |
| **Backend** | <img src="https://skillicons.dev/icons?i=fastapi,kafka" height="36" alt="FastAPI, Kafka" /> |
| **Frontend** | <img src="https://skillicons.dev/icons?i=nextjs,react,vue,electron" height="36" alt="Next.js, React, Vue, Electron" /> |
| **Database** | <img src="https://skillicons.dev/icons?i=postgres,redis,sqlite" height="36" alt="PostgreSQL, Redis, SQLite" /> |
| **DevOps · Tools** | <img src="https://skillicons.dev/icons?i=docker,githubactions,linux,git,vercel" height="36" alt="Docker, GitHub Actions, Linux, Git, Vercel" /> <br/> ![Amazon EKS](https://img.shields.io/badge/Amazon%20EKS-FF9900?style=flat-square&logo=amazoneks&logoColor=white) |
| **AI · Agent** | ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-191919?style=flat-square) ![Whisper](https://img.shields.io/badge/Whisper-412991?style=flat-square&logo=openai&logoColor=white) |
