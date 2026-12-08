# Auto Teacher

A simple web app that helps children aged **5–7** practise early **math** and **reading**.

The child picks an exercise and answers by tapping big buttons or pictures. No typing is needed.
Tasks get harder little by little as the child's score grows, and a parent sets everything up
behind a password.

![Training menu](docs/screenshots/01-tasks.png)

## Exercises

| Button      | Exercise                      | Example        |
|-------------|-------------------------------|----------------|
| `A + B`     | Addition                      | `5 + 2 = ?`    |
| `A + ?`     | Addition, find the missing number | `3 + ? = 7` |
| `A - B`     | Subtraction                   | `4 - 3 = ?`    |
| `A - ?`     | Subtraction, find the missing number | `6 - ? = 2` |
| `AAA = BBB` | Comparing numbers             | `21 ? 19` → `<`, `=` or `>` |
| `Reading`   | Read a word, pick the picture | `шины` → 🛞     |

### Reading

The child reads a word and chooses the matching picture from six options.
The built-in picture dictionary has 146 Russian words.

![Reading task](docs/screenshots/02-reading.png)

### Addition

![Addition task](docs/screenshots/03-addition.png)

### Subtraction

![Subtraction task](docs/screenshots/04-subtraction.png)

### Comparison

![Comparison task](docs/screenshots/05-comparison.png)

## How it works

1. **Pick an exercise.** The child taps one of the buttons in the training menu.
2. **Answer.** Tap a number, a sign or a picture, then press **Check answer**.
   - **Clear answer** removes the chosen answer so the child can try again.
   - **Next task** shows a new task.
3. **Score.** A correct answer adds 1 point and a wrong one takes 1 point away.
   The screen shows:
   - **Score**: points in the current session.
   - **Total score**: all points for this exercise so far.
   - **Level**: goes up every 100 points.
4. **Difficulty grows on its own.** The biggest number in a task depends on the starting level
   plus the total score, so tasks get harder as the child improves.
5. **Finish training.** Press it twice to return to the menu. The second press is there so a
   child doesn't leave by accident.

## Settings for parents

The **Settings** section is protected by the parent's password. On the first launch, fill in:

| Field              | Required | Meaning |
|--------------------|:--------:|---------|
| Parent's password  | yes      | Protects the settings from the child |
| Child name         | yes      | Shown as "Hello, …" |
| Parent's e-mail    | no       | Contact address |
| Start from level   | no       | Starting difficulty (default: 5) |
| Max level          | no       | Per exercise: the largest number a task may use. Leave it empty for no limit |

Settings and progress are saved in browser cookies for 30 days. There is no server or
account. Progress stays on that device and browser, and clearing cookies resets it.

## Getting started

You need [Node.js](https://nodejs.org/) and npm.

```bash
git clone git@github.com:0x00000000/auto-teacher-react.git
cd auto-teacher-react
npm install
npm start
```

Then open <http://localhost:3000>.

### Scripts

| Command         | What it does |
|-----------------|--------------|
| `npm start`     | Runs the app in development mode with live reload |
| `npm test`      | Runs the Jest unit tests from the `tests/` folder |
| `npm run build` | Builds a production version into `build/` |

`package.json` sets `"homepage": "."`, so you can put the `build/` folder in any directory
of a static web server, or open it from a subfolder.

## Project structure

```
public/images/illustrated-distionary/   pictures for the reading task
src/
  components/      React components: navigator, settings, training, task
  models/          app logic: settings, statistics, picture dictionary
  models/tasks/    one model per exercise type
  data-providers/  storage: cookies (in the app) and memory (in tests)
  classes/         task factory
tests/             Jest tests, organized like src/
```

### Adding a new exercise

1. Add a type to `TASK_TYPES` in `src/constants.ts`.
2. Create a model in `src/models/tasks/` that extends `BaseTaskModel`.
3. Register it in `src/classes/task-factory.ts`.
4. Add a button in `src/components/training/components/menu.tsx`.
5. Add tests in `tests/models/tasks/`.

## Built with

React 18, TypeScript, Create React App, Jest and ts-jest.
