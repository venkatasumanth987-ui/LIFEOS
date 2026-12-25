# LIFEOS | Academic planner

LIFEOS is a student planner built around one question. **What should I work on in the time I have today?** The dashboard brings deadlines, priorities and focus sessions together.

[![Live Demo](https://img.shields.io/badge/Live_Demo-26354F?style=for-the-badge&logo=vercel&logoColor=white)](https://lifeos-murex-two.vercel.app/)
[![Source Code](https://img.shields.io/badge/Source_Code-57418B?style=for-the-badge&logo=github&logoColor=white)](./src/)
[![Run Locally](https://img.shields.io/badge/Run_Locally-1565A7?style=for-the-badge&logo=vite&logoColor=white)](#run-locally)
[![Watch Video](https://img.shields.io/badge/Watch_Video-CC0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/wUnT8jKcgSk)

[![LIFEOS daily briefing and task priorities](https://github.com/user-attachments/assets/434dca97-cf31-40fb-9e27-54de7cdaa4b5)](https://lifeos-murex-two.vercel.app/)

## The problem

A lab report is due tomorrow, a quiz is coming up and there is an hour between classes. A list of deadlines tells you when work is due. To decide where to start, you also need to know how long each task will take.

## How it works

### 1. Capture a deadline

Enter `Lab report tomorrow` in Quick Add. The parser recognizes the relative date. Check the deadline and estimated duration before saving. Add quiz revision as a separate task so you can plan the two independently.

<p align="center"><img src="./docs/readme/tasks-and-due-dates.png" alt="Tasks and due dates" width="380"></p>

### 2. Make a plan for the next hour

Review the daily priorities, choose a task and open Focus Mode. A possible split is 40 minutes for the report and 20 for quiz practice. If the report takes longer, revisit the remaining task in the planner.

<p align="center"><img src="./docs/readme/daily-planner-and-schedule.png" alt="Daily planner and schedule" width="380"></p>

## Languages and tools

| Tool | Role |
| --- | --- |
| TypeScript and React | Render the dashboard, planner, task editor and Copilot interface. |
| CSS and Tailwind CSS | Style the layout, controls and task states. |
| Vite and npm | Run the development server and build the frontend. |

## Project structure

```text
LIFEOS/
â”œâ”€â”€ index.html          Browser entry point
â”œâ”€â”€ src/
â”‚   â”œâ”€â”€ main.tsx        React entry point
â”‚   â”œâ”€â”€ App.tsx         Views, task scoring and Quick Add
â”‚   â””â”€â”€ index.css       Shared styles
â””â”€â”€ package.json        Dependencies and commands
```

## Run locally

Use Node.js 22 and npm. Open the local address printed by Vite.

```bash
git clone https://github.com/venkatasumanth987-ui/LIFEOS.git
cd LIFEOS
npm ci
npm run dev
```

## Notes and resources

The [prototype](./src/App.tsx) uses a demo clock and scripted Copilot responses. Course document search, adaptive revision plans and deadline risk predictions are planned features. [Watch the walkthrough](https://youtu.be/wUnT8jKcgSk) to see the current interface.

Run `npm run build` and then `npm run preview` to inspect a production build.

## About the author

**[B Venkata Sumanth](https://github.com/venkatasumanth987-ui)**

I work on data analytics, machine learning and web applications. I enjoy turning a practical question into a project that others can run, explore and learn from.
