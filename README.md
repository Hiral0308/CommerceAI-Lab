# CommerceAI Lab

**An AI-enabled learning and dashboard platform for B.Com students**

AICW Fellowship Project (Phase 1, 2026) by Hiral Nayan Patel, Faculty of Commerce, The Maharaja Sayajirao University of Baroda

**Live website:** https://hiral0308.github.io/CommerceAI-Lab/implementation/website/
**Project video (with verbal explanation):** [project-video.mp4](project-video.mp4)

![Dashboard built from an uploaded CSV file](screenshots/18-uploaded-csv-dashboard.png)

## Project overview

CommerceAI Lab is a free website where commerce students learn Excel, AI and Canva skills on real commerce data, and where anyone can turn a spreadsheet into an interactive dashboard. It has two parts:

- **Learning hub:** 12 lessons, 16 AI prompts, an AI tutor, quizzes, mini projects, badges and progress tracking.
- **Dashboard Builder:** upload any CSV or Excel file and get KPI cards, charts, filters, AI-assisted insights and the Excel formulas behind each number. The dataset view shows exactly which columns and rows each number comes from.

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
  - works on any uploaded CSV or Excel table (sales, expenses, marks, stock, survey data); finds the header row even below title lines, and lets you pick the sheet in a workbook
  - shows the dataset first: every column, how it was read (date, number, category, text), the cleaning applied, blank cells, the first rows exactly as in the file, and statistics for every number column
  - detects columns automatically; the user can change the value column, Sum / Average / Count, the date column and two group columns
  - every KPI and chart states the columns and calculation it is built from; clicking a bar or a month filters the whole dashboard and the table of source rows
  - shows KPI cards, a trend chart, bar charts, filters and auto-insights
  - writes an optional AI summary from aggregated totals only
  - gives an Excel formula panel and CSV/PDF export
- Works on laptops and phones, can be installed as an app, and uploaded files stay in the browser

## How to view or use the project

1. **Online:** open https://hiral0308.github.io/CommerceAI-Lab/implementation/website/
2. **Offline:** download this repository (Code → Download ZIP), unzip it, and open `implementation/website/index.html` in Chrome, Edge, Firefox or Safari.
3. Start a lesson from **Courses**, or open **Dashboard Builder** and upload your own CSV or Excel file. To try it quickly, upload any file from `implementation/sample-data/`, or open one of the example datasets.
4. **Install as an app:** in Chrome or Edge, click **Install app** in the menu bar (or the install icon in the address bar). The site then opens in its own window like a desktop or phone app.
5. The AI tutor and AI summary need an internet connection. On GitHub Pages they also need a free Gemini API key, which is pasted into the page and never saved. Everything else works without one.

## Repository structure

```
CommerceAI-Lab/
├── README.md
├── project-report.pdf        (Project Report)
├── presentation.pptx         (Project PPT, with the demo video on slide 10)
├── project-synopsis.pdf      (Project Synopsis)
├── project-video.mp4         (Recorded project video with verbal explanation)
├── implementation/           (Project Implementation)
│   ├── website/              (the CommerceAI Lab website)
│   ├── sample-data/          (test CSV and Excel files)
│   └── README.md
└── screenshots/              (Project Snapshots / Screenshots)
```

## Updates after the evaluation feedback (December 2026)

| Suggestion from the panel | What changed |
|---|---|
| Show the dataset clearly | New "Your dataset" step shows the file name, size, rows and columns, each column's detected type with examples and cleaning notes, the first rows as in the file, and statistics for every number column. |
| Show the relationship between data and visualisations | Each KPI and chart has a "Built from" line naming its columns and calculation. Clicking a bar or month filters the dashboard, and the source-rows table (with the file's own row numbers) updates to match. |
| Support dynamic file uploads | Upload is now the main entry. Any CSV or Excel file works, including workbooks with several sheets or title rows above the header. Examples are clearly labelled as synthetic and can be downloaded as CSV and uploaded back. |
| Make the dashboard work on any dataset | KPIs adapt to the file: Sum, Average or Count of rows; files without dates or without number columns still get a dashboard. Tested on shop sales, student marks, a stock workbook and a survey (screenshots 17 to 21). |

## SDG alignment

- **SDG 4 Quality Education:** Target 4.4, relevant skills for employment
- **SDG 8 Decent Work and Economic Growth:** Targets 8.2 and 8.6

## Data and safety

- All sample data is synthetic, so there is no real personal or company data in this repository.
- Uploaded files are processed in the user's browser and are never uploaded. Only aggregated totals are sent to the AI service.
- No API keys, passwords or tokens are stored in this repository.

## Licence notes

SheetJS is included under the Apache 2.0 licence (`implementation/website/vendor/xlsx-LICENSE.txt`).
