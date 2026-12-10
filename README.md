# SimpleTask — Angular TP 01

SimpleTask is a small team task tracker built for Angular lab 01 (TP 01). The screen has two
columns: team members on the left, the selected member's tasks on the right. You can add a task
(title, summary, due date) and complete it. Tasks are saved in `localStorage`, so they survive a
page reload.

## What the lab covers

- Standalone components composed through the `imports` array
- Interpolation `{{ }}`, property binding `[ ]` and event binding `( )`
- Reactive state with `signal()`, `set()`, `update()` and `computed()`
- Parent/child communication with `input()`, `input.required()` and `output()`
- Control flow with `@if` / `@else` and `@for` / `track` / `@empty`
- A form with `[(ngModel)]` and `(ngSubmit)`
- Content projection with `<ng-content>` and the `date` pipe (French locale)
- Shared state in a `@Service()` injected with `inject()`, persisted to `localStorage`

## Project structure

```
src/app
├── app.ts / app.html / app.css      root component App
├── app.config.ts                    providers (French locale)
├── models.ts                        UserData, TaskData, NewTaskData
├── dummy-users.ts                   sample users
├── header/                          Header
├── user/                            User (one team member)
├── shared/card/                     Card (<ng-content> wrapper)
└── tasks/
    ├── tasks.ts                     task list of the selected user
    ├── tasks.service.ts             shared state + localStorage
    ├── task/                        Task (one task)
    └── new-task/                    NewTask (add-task dialog)
```

The answers to the lab questions are in [REPONSES.md](REPONSES.md) (in French).

## Getting started

Requirements: Node.js LTS and the Angular CLI 22.

```bash
npm install
npm start
```

Then open `http://localhost:4200/`.

To build for production:

```bash
npm run build
```

The output goes to `dist/simple-task/browser/`.

## Notes

The images in `public/` (`task-management-logo.png`, `users/user-*.jpg`) are placeholders. Replace
them with the files from the lab resources.
