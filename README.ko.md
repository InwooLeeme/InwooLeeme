<h1 align="center">InwooLeeme</h1>

<p align="center">
  <strong>백엔드 · AI 에이전트 개발자</strong><br>
  <a href="https://inwooleeme.vercel.app/">Blog</a> &nbsp;&nbsp;
  <a href="https://velog.io/@inwooleeme/posts">Velog</a> &nbsp;&nbsp;
  <a href="https://solved.ac/inwooleeme">solved.ac</a> &nbsp;&nbsp;
  <a href="./README.md">English</a>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,py,ts,fastapi,kafka,react,nextjs,postgres,redis,docker,githubactions" height="36" alt="C++, Python, TypeScript, FastAPI, Kafka, React, Next.js, PostgreSQL, Redis, Docker, GitHub Actions">
</p>

## 대표 프로젝트

<h3><img src="./assets/tmi.svg" alt="" width="32" height="32" align="middle"> &nbsp;TMI — 회전기계 설비 모니터링·AI 고장 진단 &nbsp; <strong><code>2026.10–12</code></strong></h3>

<p><strong>센서 데이터 파이프라인 · Infra/DevOps · FE (6인 팀)</strong><br>
SKALA 최종 프로젝트 90팀 중 5위 · 비공개 레포</p>

- 설비 20대·센서 135개의 1초 값과 고장 모양 **8종**을 재현하는 데이터 생성기 단독 개발
- AWS EKS 자동 배포 구성, 테스트 병렬화로 백엔드 CI 시간 **28% 단축** (9분 14초 → 6분 37초)
- 목 서버와 OpenAPI 타입 자동 생성으로 화면을 먼저 완성, 실제 API 연결 **3일 만에** 배포 환경 시연
- 시연 후 팀이 제안한 Kafka 구조를 구현, 연결이 끊기면 값을 디스크에 보관했다가 순서대로 재전송

<p><code>Python</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>Redis</code> <code>Kafka</code> <code>React</code> <code>TypeScript</code> <code>AWS EKS</code> <code>GitHub Actions</code></p>

<h3><img src="./assets/solar.svg" alt="" width="32" height="32" align="middle"> &nbsp;<a href="https://github.com/InwooLeeme/aiOps">태양광 발전량 예측 AIOps</a> &nbsp; <strong><code>2026.10–12</code></strong></h3>

<p><strong>개발 구현 (5인 팀, 이후 개인 개선)</strong></p>

- 제주 지역의 다음 날 총발전량 예측, 성능 저하 감시·자동 재학습·검증 후 모델 교체
- 팀 과제 이후 대상일 기상예보를 입력에 추가해 2024년 테스트 RMSE **515 → 298MWh** (하루 전 예보, 201일)
- 전날 값 유지 방식(623MWh)보다 오차 **52% 감소**

<p><code>Python</code> <code>FastAPI</code> <code>MLflow</code> <code>Docker</code> <code>GitHub Actions</code></p>

<h3><img src="./assets/incident.svg" alt="" width="32" height="32" align="middle"> &nbsp;<a href="https://github.com/InwooLeeme/ai_mini_project">장애 대응 에이전트</a> &nbsp; <strong><code>2026.10</code></strong></h3>

<p><strong>개인 프로젝트</strong> (수업 코드에서 시작해 기능 추가)</p>

- 모니터링 수치와 장애 대응 매뉴얼을 근거로 원인을 진단
- 키워드 일치 방식의 매뉴얼 선택을 임베딩 검색 + 모델 판정 RAG로 교체
- 진단 대상 선택 **7/9 → 9/9**, 필수 문서 검색 **4/6 → 5/6** (같은 9개 요청, 1회 측정)
- 수치는 코드로, 의미는 별도 모델로 검증하고 실패 시 확인된 수치만 안내

<p><code>LangGraph</code> <code>MCP</code> <code>FastAPI</code> <code>LangSmith</code></p>

<h3><img src="./assets/mcp.svg" alt="" width="32" height="32" align="middle"> &nbsp;PC 음성 비서 &nbsp; <strong><code>2025</code></strong></h3>

<p><strong>AI 에이전트 · 로컬 실행 서버 개발 (4인 캡스톤)</strong><br>
<a href="https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12288718">논문</a> · <a href="https://github.com/InwooLeeme/mcp-assistant">2026 재구축 코드</a></p>

- 음성 명령으로 유튜브·메모장 실행 등 PC를 제어하는 비서
- 실행 코드를 생성하던 LLM 호출을 없애고(**3회 → 2회**) 모델을 경량화해 응답 시간 **약 5초 → 2초**
- 한국정보기술학회 대학생 논문경진대회 **우수논문상**
- 2026년에 MCP 서버를 적용해 혼자 재구축

<p><code>AutoGen</code> <code>FastAPI</code> <code>React</code> <code>Electron</code> <code>MCP</code></p>

## 문제 해결

<table>
  <tr>
    <td valign="top" align="center" width="180"><strong><code>2026</code></strong><br>출제</td>
    <td width="690"><strong><a href="https://skoj.site/">SKOJ (SKALA 온라인 저지)</a></strong><br>
    SKALA 교육생 대상 채점 사이트에 약 350문제 출제</td>
  </tr>
  <tr>
    <td valign="top" align="center" width="180"><strong><code>2024–2026</code></strong><br>출제·운영</td>
    <td width="690"><strong>JBNUPC (전북대 프로그래밍 대회)</strong><br>
    문제 출제 및 대회 운영</td>
  </tr>
  <tr>
    <td valign="top" align="center" width="180"><strong><code>2024.03–2025.12</code></strong><br>동아리</td>
    <td width="690"><strong>ALPS 알고리즘 동아리</strong><br>
    주간 문제 풀이 스터디, ICPC·UCPC 참가</td>
  </tr>
  <tr>
    <td valign="top" align="center" width="180"><strong><code>2022–2025</code></strong><br>대회</td>
    <td width="690"><strong>UCPC 예선</strong><br>
    2022년 240위 · 2024년 132위 · 2025년 135위</td>
  </tr>
</table>

[![solved.ac](https://mazassumnida.wtf/api/v2/generate_badge?boj=inwooleeme)](https://solved.ac/inwooleeme/)

## 주요 수상

| 연도 | 대회 및 주최 기관 | 수상 |
| --- | --- | --- |
| <strong><code>2025</code></strong> | **전북대 ICPC 경시대회**<br>전북대학교 공과대학 | **금상** |
| <strong><code>2025</code></strong> | **대학생 논문경진대회**<br>한국정보기술학회 | **우수논문상** |
| <strong><code>2024</code></strong> | **전북대 ICPC 경시대회**<br>전북대학교 공과대학 | **금상** |
| <strong><code>2024</code></strong> | **제7회 SW프로그래밍 경진대회 (호남·제주권)**<br>전남대·군산대·순천대·전북대 SW중심대학사업단 | **장려상** |

## 학력 및 교육

<table>
  <tr>
    <td valign="top" align="center" width="180"><strong><code>2026.07–2026.12</code></strong><br>부트캠프</td>
    <td width="690"><strong>SKALA (SK AI Leader Academy)</strong><br>
    4기 수료</td>
  </tr>
  <tr>
    <td valign="top" align="center" width="180"><strong><code>2019.03–2026.08</code></strong><br>공학사</td>
    <td width="690"><strong>전북대학교</strong><br>
    소프트웨어공학과</td>
  </tr>
</table>

## 자격증

<code>정보처리기사</code> <code>SQL 개발자(SQLD)</code> <code>데이터분석 준전문가(ADsP)</code> <code>한국사능력검정시험 1급</code>
