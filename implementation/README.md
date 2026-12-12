# Implementation: CommerceAI Lab website

A single-page web app with no build step. Open `website/index.html` in a browser, or visit the live site at https://hiral0308.github.io/CommerceAI-Lab/implementation/website/

## Sections

The menu switches between sections; for example, `index.html#courses` opens Courses.

| Section | What it does |
|---|---|
| Home | Continue-learning card, progress stats, links to every section |
| Courses | 4 modules and 12 lessons, each with key steps, a task and a ready-made AI prompt |
| AI shortcuts | 16 searchable prompts; copy them, send them to the tutor, or mark them as learned |
| AI tutor | Chat tutor (Claude inside claude.ai; Gemini API key elsewhere) |
| Quizzes | 5 questions per module, explanations, best score saved, AI practice questions |
| Projects | 4 mini projects with step checklists that open sample data in the Dashboard Builder |
| My progress | Module and quiz progress, 11 badges, streak, CSV row for the faculty Power BI dashboard |
| Dashboard Builder | Turns a spreadsheet into a dashboard (details below) |

Progress is stored in the browser's localStorage under the key `commerceai-lab-v1`.

## Dashboard Builder

| Step | What the code does | Function in `website/index.html` |
|---|---|---|
| Read | Parses CSV (comma, semicolon or tab) or Excel (SheetJS, any sheet); finds the header row even below title lines | `parseCSV`, `gridToRows`, `readFile` |
| Detect | Profiles columns as date, number, category or text, with examples, blanks and cleaning notes; picks value, calculation, date and group columns | `profile`, `guess` |
| Show the data | Dataset view: column table with "used for", first rows as in the file, statistics for every number column | `renderDataset` |
| Clean | Converts ₹, commas, Rs/INR, brackets, DD/MM/YYYY, 15-Apr-25 and Excel serial dates | `toNum`, `toDate` |
| Analyse | Sum, Average or Count by month and by group, KPIs for the current filters, "built from" captions, click-to-filter | `aggr`, `monthly`, `groupSum`, `render`, `setFilters` |
| Explain | Insight rules: peaks, half-on-half growth, spikes above 1.5 standard deviations, top-group share, fastest-growing group, budget variance | `insights` |
| Teach | Writes the matching Excel formulas using the real column letters | `excelSteps` |
| Draw | SVG line and bar charts with hover tooltips | `lineChart`, `barChart` |
| AI | Sends aggregated totals only and shows a manager summary | `#btnAi` handler, `CA.ai` |

## Sample data

- Built-in samples, generated inside the page: sales register (1,200 invoices), business expense book (207 entries) and student club budget vs spend (57 rows). For a direct link to a sample, add `?sample=sales`, `?sample=expenses` or `?sample=fees` to the website address.
- `sample-data/ledger_ddmmyyyy_sample.csv`: a ledger with DD/MM/YYYY dates and comma-formatted rupee amounts.
- `sample-data/branch_revenue_sample.xlsx`: an Excel file with monthly revenue for two branches.
- `sample-data/shop_sales_demo.csv`: a shop's bill register, 286 rows, DD/MM/YYYY dates and amounts like "6,120".
- `sample-data/student_marks.csv`: marks of 60 students in 4 subjects (no dates; the dashboard uses Average).
- `sample-data/stock_workbook.xlsx`: a two-sheet workbook with title lines above the header row.
- `sample-data/survey.csv`: a survey with no number columns (the dashboard counts rows).
- Each built-in example can also be downloaded as CSV from the upload screen and uploaded back.

## AI set-up (optional)

Inside claude.ai the tutor uses Claude automatically. Anywhere else, create a free API key in Google AI Studio and paste it into the key box on the AI tutor page or the dashboard. The key is kept only in the page's memory. The model is set by the `gemini-flash-latest` name in the `ai()` function in `website/index.html`.
