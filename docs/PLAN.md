# GitHub Scout — Build Plan & Conversation Log

## The Journey: From Search to Photo

### Step 1: The Search Box ✅
- Created `SearchBar.vue` with a text input and button
- `v-model="userName"` is a "two-way radio" — syncs typed text into a box
- `ref<string>('')` creates the "box" that remembers what you type
- Button click calls `handleSearch()` which validates input

### Step 2: The API Call ✅
- Updated `SearchBar.vue` to call `https://api.github.com/users/{name}`
- Added `isLoading` (spinner box) and `errorMsg` (warning sign) boxes
- `emit('found', user)` — the child "raises its hand" to tell the parent it found someone
- Wrapped in `try / catch` so errors don't break the page

### Step 3: Show the Results ✅
- Created `UserProfile.vue` — a card with photo, name, bio, followers, repos
- `defineProps<{ user }>` — the parent "hands down" data to this child
- `App.vue` holds a `selectedUser` box (display board) that connects SearchBar to UserProfile
- `<UserProfile v-if="selectedUser">` — a "light switch" that only shows when there's data

### Step 4: Dark Theme ✅
- Updated all colors to GitHub's dark palette
- Background: `#0d1117`, cards: `#161b22`, text: `#e6edf3`, muted: `#8b949e`
- Green search button, blue accents
- Fixed: `style.css` wasn't imported in `main.ts` — added `import './style.css'`

## File Structure
```
src/
  main.ts                        ← entry point, mounts the app
  style.css                      ← global dark theme styles
  App.vue                        ← root shell, holds selectedUser state
  components/
    SearchBar.vue                ← input, button, API call, error handling
    UserProfile.vue              ← photo card with user info
```

## Key Concepts Used (Plain English)
| Vue term | What it means |
|----------|--------------|
| `ref` | A "box" that holds a value Vue can watch |
| `v-model` | A "two-way radio" — input and data stay in sync |
| `v-if` | A "light switch" — turns HTML on or off |
| `emit` | A child "raising its hand" to tell the parent something |
| `props` | "Hand-me-downs" — a parent gives data to a child |
| `interface` | A "blueprint" — describes what data looks like |

## Commands
| Task | Command |
|------|---------|
| Start dev server | `npm run dev` |
| Type-check | `npx vue-tsc --noEmit` |
| Build for production | `npm run build` |
