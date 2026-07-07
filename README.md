# Coders — Challenges Page (Home)

Assignment: **Challenges Page** (home page) for the Coders application.

The home page displays general information about the platform: the list of
challenges, challenge categories, top trending categories and the top 4 ranked
coders.

## Implemented features

### Navbar (`src/components/Navbar.jsx`)
- Logo and links for **Challenges** and **Leaderboard** on the left side
- **Profile avatar, user name and theme toggle** on the right side
- **Dropdown** with profile options that opens when the user clicks on their
  avatar (closes on outside click)

### CategoriesList (`src/components/CategoriesList.jsx`)
- Maps through the categories array and renders individual **Category**
  components

### ChallengesList (`src/components/ChallengesList.jsx`)
- Table populated with the dummy challenges data from the assignment
- **Scrollable container** so the table does not overflow the page
- Status icons from **react-icons**: `BsCheck2Circle` (Completed),
  `LuFileSpreadsheet` (Attempted), `FaRegHourglass` (Pending)
- **Tooltip** on hover over the status icon with the status description
- Challenge titles link to the workspace page

### TrendingCategoriesBox (`src/components/TrendingCategoriesBox.jsx`)
- Lists the most submitted categories with the number of challenges available
  in each category

### TopKCodersList (`src/components/TopKCodersList.jsx`)
- Renders **CoderCard** components showing the avatar (if it exists), a rank
  icon, the coder's name and score

### Router
- The components are laid out in a **Home** page component, accessible via two
  link paths: **`/`** and **`/challenges`**

### Theme toggle (Redux)
- A **`theme` slice** in the Redux store with a toggle action
- Toggle component in the Navbar dispatches the action on click
- Dark theme colors from the project introduction (navbar `#23155B`, main
  background `#4322C9A3`)
- **Optional task done:** the theme configuration is stored in the browser's
  localStorage, so it is restored after closing the tab or browser

## How to run

```bash
npm install
npm run dev
```

Open http://localhost:5173 and sign in with any email and a password of 6+
characters.

## Tech stack

React 18 + Vite, TailwindCSS, Redux Toolkit, React Router v6, react-icons.

## Project structure

```
src/
├── components/
│   ├── Navbar.jsx
│   ├── CategoriesList.jsx
│   ├── ChallengesList.jsx
│   ├── TrendingCategoriesBox.jsx
│   └── TopKCodersList.jsx
├── pages/
│   └── Home.jsx            # routes / and /challenges
└── redux/
    └── themeSlice.js       # theme state + toggle action
```
