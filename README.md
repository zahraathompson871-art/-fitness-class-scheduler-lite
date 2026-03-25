# FlexZone Fitness Scheduler

A small Vue 3 app for managing fitness class sessions. Users can add new classes, view scheduled sessions, and remove classes from the list through a simple dashboard interface.

## Features

- Add a new fitness class with class name, coach, date, time, and capacity
- Validate form input before adding a class
- Display all scheduled classes in a styled card layout
- Show the total number of scheduled sessions
- Remove sessions from the schedule
- Responsive layout for desktop and mobile screens

## Screenshot

![FlexZone Fitness Scheduler Screenshot](./Screenshot%202026-03-25%20105929.png)

## Built With

- Vue 3
- Vite
- CSS

## Running the Project

Requirements:

- Node.js `^20.19.0` or `>=22.12.0`
- npm

Install dependencies:

```sh
npm install
```

Start the development server:

```sh
npm run dev
```

Then open the local URL shown in the terminal, usually:

```text
http://localhost:5173/
```

Build for production:

```sh
npm run build
```

Preview the production build locally:

```sh
npm run preview
```

Windows PowerShell note:

If PowerShell blocks `npm` scripts, use:

```sh
npm.cmd install
npm.cmd run dev
```

## Project Structure

```text
src/
  components/
    AddClassForm.vue
    ClassList.vue
  App.vue
  main.js
  style.css
```

## How It Works

- `App.vue` stores the session data and handles adding and deleting classes.
- `AddClassForm.vue` manages the form inputs and validation.
- `ClassList.vue` displays all scheduled sessions.
- `style.css` contains the custom styling and responsive layout.

## Sample Data

The app starts with example sessions already loaded so the interface is not empty on first launch.

## Notes

- This project uses the Vue Options API.
- Session IDs are generated with `Date.now()` when a new class is added.
