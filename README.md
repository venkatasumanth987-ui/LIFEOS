# LIFEOS | Academic planner

**What should I study next?** LIFEOS helps college students choose a priority, plan a study session and keep track of upcoming deadlines in one dashboard.

[![Live Demo](https://img.shields.io/badge/Live_Demo-26354F?style=for-the-badge&logo=vercel&logoColor=white)](https://lifeos-murex-two.vercel.app/)
[![Source Code](https://img.shields.io/badge/Source_Code-57418B?style=for-the-badge&logo=github&logoColor=white)](./src/)
[![Run Locally](https://img.shields.io/badge/Run_Locally-1565A7?style=for-the-badge&logo=vite&logoColor=white)](#run-locally)
[![Watch Video](https://img.shields.io/badge/Watch_Video-CC0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/wUnT8jKcgSk)

[![LIFEOS daily briefing and task priorities](https://github.com/user-attachments/assets/434dca97-cf31-40fb-9e27-54de7cdaa4b5)](https://lifeos-murex-two.vercel.app/)

## Try the prototype

Suppose you have a lab report due tomorrow, a quiz on Friday and an hour free between classes. Here’s one way to plan that hour in LIFEOS.

1. **Add the work.** Use Quick Add to capture the lab report and quiz revision as separate tasks. Check the details in Tasks.
2. **Choose a priority.** Open the daily briefing on the home dashboard. Compare the suggested priorities with your deadlines and decide which task needs attention first.
3. **Plan the hour.** Use the Planner to set aside time for the report. Leave a shorter session for reviewing quiz questions.
4. **Start a session.** Open Focus Mode and work on one task. When you finish, update the task list and review what remains.

The prototype also includes a profile and a Copilot chat interface. The roadmap below describes the planned AI capabilities.

## Video walkthrough

[![Watch the LIFEOS prototype walkthrough on YouTube](https://img.youtube.com/vi/wUnT8jKcgSk/hqdefault.jpg)](https://youtu.be/wUnT8jKcgSk)

## Run locally

LIFEOS uses React, TypeScript, Vite and Tailwind CSS. Install Node.js 18 or newer and npm, then run these commands from the directory where you want to keep the project.

```bash
git clone https://github.com/venkatasumanth987-ui/LIFEOS.git
cd LIFEOS
npm ci
npm run dev
```

Open the address Vite prints in the terminal, usually [localhost:5173](http://localhost:5173). Keep the terminal open while you use the app.

To check the production build, stop the development server and run the following commands from the same folder.

```bash
npm run build
npm run preview
```

### Explore the code

| File | What to look for |
| --- | --- |
| [src/main.tsx](./src/main.tsx) | Where React mounts the application |
| [src/App.tsx](./src/App.tsx) | Dashboard, planner and task interactions |
| [src/index.css](./src/index.css) | Shared styles |
| [package.json](./package.json) | Dependencies and npm scripts |

## Roadmap

The first release covers daily planning. The next goal is to connect the work on a student’s calendar with the material they need to study.

| Phase | Status | Scope |
| --- | --- | --- |
| 1. Daily planning | Live prototype | Dashboard, tasks, planner and focus sessions |
| 2. Academic materials | Planned | Organize notes, PDFs, syllabi and previous papers by subject. Connect each topic to relevant assignments and exams. |
| 3. Adaptive study plans | Planned | Use available time, deadlines and learning progress to recommend sessions. Flag weeks when the workload exceeds the time available. |
| 4. Exam preparation | Planned | Support topic revision, mock exams, programming practice and viva preparation. |

### How adaptive planning would work

Imagine the lab report takes the full hour. The planner would check the quiz date, find the next available study period and suggest moving revision there. If time is short, it would highlight topics that still need practice and explain why they take priority.

To support this workflow, we plan to explore secure sign-in, a backend for saving study history and document retrieval for answering questions from course materials. These features are still under consideration. The order of development may change as we learn how students use the prototype.
