<h1 align="center">InwooLeeme</h1>

<p align="center">
  <strong>Backend · AI Agent Developer</strong><br>
  <a href="https://inwooleeme.vercel.app/">Blog</a> &nbsp;&nbsp;
  <a href="https://velog.io/@inwooleeme/posts">Velog</a> &nbsp;&nbsp;
  <a href="https://solved.ac/inwooleeme">solved.ac</a> &nbsp;&nbsp;
  <a href="./README.ko.md">한국어</a>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,py,ts,fastapi,kafka,react,nextjs,postgres,redis,docker,githubactions" height="36" alt="C++, Python, TypeScript, FastAPI, Kafka, React, Next.js, PostgreSQL, Redis, Docker, GitHub Actions">
</p>

## Selected Projects

<h3><img src="./assets/tmi.svg" alt="" width="32" height="32" align="middle"> &nbsp;TMI — Rotating Machinery Monitoring &amp; AI Fault Diagnosis &nbsp; <strong><code>2026.10–12</code></strong></h3>

<p><strong>Sensor Data Pipeline · Infra/DevOps · Frontend (Team of 6)</strong><br>
5th of 90 teams in the SKALA final project · Private repository</p>

- Solely built a data generator that simulates 1-second values from 135 sensors on 20 machines, with **8 fault patterns**
- Set up automated AWS EKS deployment and parallelized tests, cutting backend CI time by **28%** (9m 14s → 6m 37s)
- Built screens first with a mock server and OpenAPI-generated types, then demoed on the deployed environment **3 days** after connecting the real API
- After the demo, implemented the Kafka architecture proposed by the team, buffering values to disk during disconnects and resending them in order

<p><code>Python</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>Redis</code> <code>Kafka</code> <code>React</code> <code>TypeScript</code> <code>AWS EKS</code> <code>GitHub Actions</code></p>

<h3><img src="./assets/solar.svg" alt="" width="32" height="32" align="middle"> &nbsp;<a href="https://github.com/InwooLeeme/aiOps">Solar Power Forecasting AIOps</a> &nbsp; <strong><code>2026.10–12</code></strong></h3>

<p><strong>Development (Team of 5, later improved on my own)</strong></p>

- Forecasts next-day total solar generation in Jeju, with performance monitoring, automated retraining and validated model replacement
- After the team assignment, added target-day weather forecasts, lowering 2024 test RMSE from **515 to 298 MWh** (day-ahead forecasts, 201 days)
- **52% lower** error than repeating the previous day (623 MWh)

<p><code>Python</code> <code>FastAPI</code> <code>MLflow</code> <code>Docker</code> <code>GitHub Actions</code></p>

<h3><img src="./assets/incident.svg" alt="" width="32" height="32" align="middle"> &nbsp;<a href="https://github.com/InwooLeeme/ai_mini_project">Incident Response Agent</a> &nbsp; <strong><code>2026.10</code></strong></h3>

<p><strong>Personal Project</strong> (extended from course starter code)</p>

- Diagnoses incident causes from monitoring metrics and runbooks
- Replaced keyword-based runbook selection with RAG combining embedding search and model judgment
- Target selection **7/9 → 9/9**, required document retrieval **4/6 → 5/6** (same 9 requests, single run)
- Checks figures in code and meaning with a separate model; returns only verified figures if checks fail

<p><code>LangGraph</code> <code>MCP</code> <code>FastAPI</code> <code>LangSmith</code></p>

<h3><img src="./assets/mcp.svg" alt="" width="32" height="32" align="middle"> &nbsp;PC Voice Assistant &nbsp; <strong><code>2025</code></strong></h3>

<p><strong>AI Agent &amp; Local Execution Server (Capstone, Team of 4)</strong><br>
<a href="https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12288718">Paper (Korean)</a> · <a href="https://github.com/InwooLeeme/mcp-assistant">2026 Rebuild</a></p>

- Controls a PC by voice, such as opening YouTube or Notepad
- Removed the LLM call that generated execution code (**3 → 2 calls**) and switched to a lighter model, reducing response time from **about 5s to 2s**
- **Excellent Paper Award**, Korean Institute of Information Technology undergraduate paper competition
- Rebuilt it on my own in 2026 with an MCP server

<p><code>AutoGen</code> <code>FastAPI</code> <code>React</code> <code>Electron</code> <code>MCP</code></p>

## Problem Solving

<table>
  <tr>
    <td valign="top" align="center" width="180"><strong><code>2026</code></strong><br>Problem Setter</td>
    <td width="690"><strong><a href="https://skoj.site/">SKOJ (SKALA Online Judge)</a></strong><br>
    Authored about 350 problems for SKALA trainees</td>
  </tr>
  <tr>
    <td valign="top" align="center" width="180"><strong><code>2024–2026</code></strong><br>Setter · Staff</td>
    <td width="690"><strong>JBNUPC (JBNU Programming Contest)</strong><br>
    Authored problems and ran the contest</td>
  </tr>
  <tr>
    <td valign="top" align="center" width="180"><strong><code>2024.03–2025.12</code></strong><br>Club</td>
    <td width="690"><strong>ALPS Algorithm Club</strong><br>
    Weekly problem-solving study; competed in ICPC and UCPC</td>
  </tr>
  <tr>
    <td valign="top" align="center" width="180"><strong><code>2022–2025</code></strong><br>Contest</td>
    <td width="690"><strong>UCPC Preliminary</strong><br>
    240th (2022) · 132nd (2024) · 135th (2025)</td>
  </tr>
</table>

[![solved.ac](https://mazassumnida.wtf/api/v2/generate_badge?boj=inwooleeme)](https://solved.ac/inwooleeme/)

## Selected Awards

| Year | Event & Organizer | Award |
| --- | --- | --- |
| <strong><code>2025</code></strong> | **JBNU ICPC Contest**<br>College of Engineering, Jeonbuk National University | **Gold** |
| <strong><code>2025</code></strong> | **Undergraduate Paper Competition**<br>Korean Institute of Information Technology | **Excellent Paper Award** |
| <strong><code>2024</code></strong> | **JBNU ICPC Contest**<br>College of Engineering, Jeonbuk National University | **Gold** |
| <strong><code>2024</code></strong> | **7th SW Programming Contest (Honam·Jeju)**<br>SW-Centered University Projects of Chonnam, Kunsan, Sunchon and Jeonbuk National Universities | **Encouragement Award** |

## Education & Training

<table>
  <tr>
    <td valign="top" align="center" width="180"><strong><code>2026.07–2026.12</code></strong><br>Bootcamp</td>
    <td width="690"><strong>SKALA (SK AI Leader Academy)</strong><br>
    Completed the 4th cohort</td>
  </tr>
  <tr>
    <td valign="top" align="center" width="180"><strong><code>2019.03–2026.08</code></strong><br>B.Eng.</td>
    <td width="690"><strong>Jeonbuk National University</strong><br>
    Software Engineering</td>
  </tr>
</table>

## Certifications

<code>Engineer Information Processing</code> <code>SQLD</code> <code>ADsP</code> <code>Korean History Proficiency Test Level 1</code>
