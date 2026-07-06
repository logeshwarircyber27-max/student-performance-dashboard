# Student Performance Analytics Dashboard

An interactive analytics dashboard that visualizes student academic performance — built to practice real-world data visualization, filtering, and dashboard design skills. Runs entirely in the browser with no backend required.

## Live Demo

Enable **GitHub Pages** (Settings → Pages → Deploy from `main` branch, `/root`):
`https://<your-username>.github.io/student-performance-dashboard/`

## Features

- **KPI summary cards** — total students, average score, pass rate, top performer
- **Interactive charts**
  - Bar chart: average score by subject
  - Doughnut chart: grade distribution (A/B/C/F)
  - Line chart: score trend across test cycles
  - Horizontal bar chart: top 5 ranked students
- **Filtering** by class and subject, updates all charts and KPIs live
- **CSV upload** — replace the built-in sample dataset with your own data (columns: `name, class, subject, score, cycle`)
- **Data table** with color-coded grade badges
- Fully responsive, dark-themed UI

## How to Run

No installation needed.

```bash
git clone https://github.com/<your-username>/student-performance-dashboard.git
cd student-performance-dashboard
open index.html   # or double-click the file
```

## Uploading Your Own Data

Click **Upload CSV** and select a `.csv` file with these columns:

| name | class | subject | score | cycle |
|---|---|---|---|---|
| Aditi Rao | 10-A | Mathematics | 92 | Cycle 1 |

The dashboard will automatically recalculate all KPIs and charts based on the uploaded data.

## Tech Stack

- HTML5, CSS3 (custom properties, no frameworks)
- Vanilla JavaScript
- [Chart.js](https://www.chartjs.org/) — data visualization
- [PapaParse](https://www.papaparse.com/) — CSV parsing

## Project Structure

```
student-performance-dashboard/
├── index.html      # Full application (UI, charts, logic)
├── README.md        # Project documentation
└── LICENSE           # MIT License
```

## Why This Project

This project demonstrates:
- Working with structured data (grouping, aggregation, filtering)
- Building dynamic, interactive data visualizations
- Handling file input (CSV parsing) client-side
- Designing a clean, responsive dashboard UI
- Writing modular, maintainable JavaScript without a framework

## Possible Future Improvements

- Persist uploaded data with local storage or a backend database
- Export filtered views as PDF/CSV reports
- Add per-student detail drill-down view
- Multi-file comparison (compare two test cycles side by side)

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
