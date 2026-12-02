# CommerceAI Lab

**An AI-enabled learning and dashboard platform for B.Com students**

AICW Fellowship Project (Phase 1, 2026) by Hiral Nayan Patel, Faculty of Commerce, The Maharaja Sayajirao University of Baroda

**Live website:** https://hiral0308.github.io/CommerceAI-Lab/
**Demo video (narrated by Hiral):** [documentation/demo-video.mp4](documentation/demo-video.mp4) | [Dashboard Builder demo (silent)](documentation/dashboard-builder-demo.mp4)

![CommerceAI Lab dashboard](screenshots/09-dashboard.png)

## Project overview

CommerceAI Lab is a free website where commerce students learn Excel, AI and Canva skills on real commerce data, and where anyone can turn a spreadsheet into an interactive dashboard. It has two parts:

- **Learning hub:** 12 lessons, 16 AI prompts, an AI tutor, quizzes, mini projects, badges and progress tracking.
- **Dashboard Builder:** upload a CSV or Excel file and get KPI cards, charts, filters, AI-assisted insights and the Excel formulas behind each number.

## Problem statement

Many B.Com students have limited hands-on skill with Excel, AI assistants and presentation tools. Colleges usually teach these tools separately, so students rarely practise the full workflow: analyse the data, interpret it with AI, then present it. Student clubs and small businesses also keep their accounts in spreadsheets, but they can't turn them into dashboards without Power BI skills.

## Objective

Build and pilot a free, AI-enabled platform that teaches commerce students an integrated Excel + AI + presentation workflow. The same platform lets non-experts turn their data into verified insights.

## Tools used

| Tool | Purpose |
|---|---|
| HTML, CSS, JavaScript | The website (single page, no installation) |
| SheetJS | Reading Excel (.xlsx / .xls) files |
| Claude / Gemini API | AI tutor, AI practice questions and AI dashboard summary |
| Rule-based insight engine (JavaScript) | Automatic findings: peaks, growth, spikes, top groups, budget variance |
| Microsoft Excel, Copilot / ChatGPT, Canva | Where students practise what they learn |
| Power BI Desktop | Faculty dashboard of student progress |
| GitHub and GitHub Pages | Code repository and free hosting |

## Key features

- 4 modules and 12 commerce-specific lessons (Excel, AI + Excel, Canva, capstone)
- 16 searchable AI shortcuts (prompts) that students can copy, send to the tutor and mark as learned
- AI tutor for Excel, AI, Canva and commerce questions
- 4 quizzes (20 questions) with explanations, best scores saved and AI practice questions
- 4 mini projects with step checklists linked to sample datasets
- 11 badges, a day streak and a progress page with a CSV export for the faculty Power BI dashboard
- Dashboard Builder:
  - reads CSV/XLSX files and understands Indian dates and rupee amounts
  - detects columns automatically
  - shows KPI cards, a trend chart, bar charts, filters and auto-insights
  - writes an optional AI summary from aggregated totals only
  - gives an Excel formula panel and CSV/PDF export
- Works on laptops and phones, can be installed as an app, and uploaded files stay in the browser

## How to view or use the project

1. **Online:** open https://hiral0308.github.io/CommerceAI-Lab/.
2. **Offline:** download this repository (Code → Download ZIP), unzip it, and open `implementation/website/index.html` in Chrome, Edge, Firefox or Safari.
3. Start a lesson from **Courses**, or open **Dashboard Builder** and click a sample dataset. You can also drop in a file from `implementation/sample-data/`.
4. **Install as an app:** in Chrome or Edge, click **Install app** in the menu bar (or the install icon in the address bar). The site then opens in its own window like a desktop or phone app.
5. The AI tutor and AI summary need an internet connection. On GitHub Pages they also need a free Gemini API key, which is pasted into the page and never saved. Everything else works without one.

See [documentation/user-guide.pdf](documentation/user-guide.pdf) for a step-by-step guide.

## Repository structure

```
CommerceAI-Lab/
├── README.md
├── index.html                    (opens the website on GitHub Pages)
├── project-report.pdf / .docx    (AICW project report)
├── presentation.pptx / .pdf      (AICW project presentation)
├── project-synopsis.pdf / .docx  (AICW project synopsis)
├── implementation/
│   ├── website/                  (the website: index.html, app manifest, icons, vendor/)
│   ├── sample-data/              (test CSV and Excel files)
│   └── README.md
├── screenshots/                  (16 screenshots of the working website)
└── documentation/
    ├── user-guide.pdf
    ├── demo-video.mp4            (narrated website tour)
    ├── dashboard-builder-demo.mp4
    ├── voiceover-script.md
    ├── dfd-level-0.png
    └── dfd-level-1.png
```

## SDG alignment

- **SDG 4 Quality Education:** Target 4.4, relevant skills for employment
- **SDG 8 Decent Work and Economic Growth:** Targets 8.2 and 8.6

## Data and safety

- All sample data is synthetic, so there is no real personal or company data in this repository.
- Uploaded files are processed in the user's browser and are never uploaded. Only aggregated totals are sent to the AI service.
- No API keys, passwords or tokens are stored in this repository.

## Licence notes

SheetJS is included under the Apache 2.0 licence (`implementation/website/vendor/xlsx-LICENSE.txt`).
