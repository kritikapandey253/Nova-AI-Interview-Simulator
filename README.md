# Nova · AI Interview Simulator

[![GitHub stars](https://img.shields.io/github/stars/kritikapandey253/Nova-AI-Interview-Simulator?style=social)](https://github.com/kritikapandey253/Nova-AI-Interview-Simulator/stargazers)

**A voice-based AI interview panel for any job in any industry, built on n8n.**
Nova reads the job description, asks what a real hiring manager would ask, listens to spoken answers, probes vague ones, corrects wrong ones out loud, and ends with a skill scorecard and a learning roadmap.

[**▶ Try the live demo**](https://kritikapandey253.github.io/portfolio-hr-analytic/nova.html) · [**🎬 Watch the 80-second explainer**](assets/Nova_AI_Interviewer_Explainer.mp4) · [n8n workflow JSON](Nova_Interviewer_v4_Professional.json)

![Nova interview call](assets/interview-call.jpg)

---

## Table of Contents

- [Meet the panel](#meet-the-panel)
- [Features](#features)
- [How it works](#how-it-works)
- [Preview](#preview)
- [Run your own copy](#run-your-own-copy)
- [Design notes](#design-notes)
- [What This Project Demonstrates](#what-this-project-demonstrates)
- [Limitations](#limitations)

---

## Meet the panel

| Interviewer | Title | Best for |
| --- | --- | --- |
| Nova Mehta | Senior Hiring Manager | Any role; the default, balanced panel |
| Arjun Rao | Technical Lead | Analytics, IT and other technical rounds |
| Priya Nair | HR Business Partner | HR, people and behavioural rounds |

![The three interviewers](assets/interviewers.jpg)

---

## Features

- **Any role, any industry**: ready skill sets for Data Analytics, HR, Business Analysis, Digital Marketing, Finance, Sales and Software, plus "Other" for any role.
- **JD-based interviews**: paste a job description and every question comes from it, in panel order: role fit, technical, business scenarios, behavioural.
- **Live job search**: Indeed, Naukri, LinkedIn, company career pages and other portals through Firecrawl, then a prep kit for the chosen vacancy.
- **Voice in and out**: questions are spoken aloud; answers can be spoken (Chrome speech recognition), typed, or fully hands-free (auto-send after a 3.5 second pause).
- **Real panel behaviour**: follow-up questions on vague answers, and a spoken correction plus a model answer whenever a score is below 7/10.
- **Communication analytics**: words per answer, speaking pace (words per minute) and filler words.
- **Scorecard and roadmap**: score per skill vs self-rating, correct answers for every missed question, a 4 to 6 week learning plan, portfolio project ideas, and a downloadable report.
- **HR round**: salary expectation, notice period and motivation, using only published pay data.
- **English or Hinglish**, three interviewer styles (Friendly mentor, Professional, Tough panel), and an offline question bank fallback.

---

## How it works

```mermaid
flowchart LR
  B["Browser<br/>nova.html · speech in/out"] -->|POST action| A["n8n · Nova API webhook"]
  A --> R{Route Action}
  R -->|llm| G["Groq · openai/gpt-oss-20b"]
  R -->|search| FS["Firecrawl · search jobs"]
  R -->|scrape| FJ["Firecrawl · read JD"]
  R -->|status| S["ok"]
  G & FS & FJ & S -->|JSON reply| B
```

| Layer | Tool |
| --- | --- |
| Front end | One HTML page (vanilla JS), hosted on GitHub Pages; Web Speech API for voice |
| Orchestration | n8n workflow: 2 webhooks, input validation, Switch router, HTTP Request nodes, Respond to Webhook |
| AI | Groq chat completions, `openai/gpt-oss-20b`, JSON mode for structured output |
| Job data | Firecrawl v2 search and scrape |

The API takes one endpoint with an `action` of `llm`, `search`, `scrape` or `status`, and always answers with JSON, including readable errors (for example "Groq error 401: the API key in n8n is wrong or missing").

---

## Preview

| Job description | Spoken correction | Scorecard |
| --- | --- | --- |
| ![JD](assets/job-description.jpg) | ![Correction](assets/correction.jpg) | ![Scorecard](assets/scorecard.jpg) |

---

## Run your own copy

1. Import `Nova_Interviewer_v4_Professional.json` into n8n.
2. Create two **Bearer Auth** credentials: `Groq API key` (from console.groq.com) on the Groq node, and `Firecrawl API key` (from firecrawl.dev) on both Firecrawl nodes.
3. Publish the workflow. The page is served at `https://<your-instance>/webhook/nova-free-v3`.
4. For spoken answers, host `nova.html` on any https site (for example GitHub Pages) and set `NOVA_API` inside it to your API webhook. n8n Cloud serves webhook pages in a security sandbox that blocks the microphone.

Never commit API keys: they live only in n8n credentials.

---

## Design notes

- The page is hosted outside n8n so Chrome can grant microphone access; n8n keeps the AI and job search.
- Groq JSON mode plus one automatic retry keeps question generation reliable.
- Salary figures are shown only when a posting publishes them.
- Profile settings stay in the browser; no interview data is stored on a server.

---

## What This Project Demonstrates

- Building a voice interface in plain JavaScript
- Orchestrating LLM and job-search APIs through n8n
- Turning interview answers into scores and a learning plan
- Keeping API keys in n8n, out of the repository

---

## Limitations

- Spoken answers use Chrome speech recognition
- The microphone needs the page to be hosted outside n8n Cloud
- Running your own copy needs Groq and Firecrawl API keys

---

**⭐ If you find this project useful, please give it a star.**

---

## Contact & Profile

**Kritika Pandey**  
Email: [kritika.pandey253@gmail.com](mailto:kritika.pandey253@gmail.com)  
LinkedIn: https://www.linkedin.com/in/kritika-pandey-25b387420  
Portfolio: https://kritikapandey253.github.io/portfolio-hr-analytic/
