# Count Button Project

A simple React + Vite demo that shows how a local variable works differently from React state.

## What this project does

This app renders a button and a counter display. Clicking the button increments a local variable and logs the new value to the browser console.

The important learning point is that the UI does not update when the counter is stored in a plain local variable. In React, state changes are what trigger re-renders. This project demonstrates that behavior clearly.

## Tech stack

- React
- Vite
- Tailwind CSS
- ESLint

## Project structure

- `src/App.jsx` — main component with the counter logic and rendered UI
- `src/main.jsx` — app entry point
- `index.html` — Vite HTML entry

## Run locally

1. Install dependencies:

   ```bash
   npm install
   ```

2. Start the development server:

   ```bash
   npm run dev
   ```

3. Open the local URL shown in the terminal.

## Build for production

```bash
npm run build
```

## Learn from this example

- A plain local variable like `let count = 0` is recreated on render.
- Updating it inside an event handler does not re-render the component.
- To make the UI update, use React state such as `useState`.
