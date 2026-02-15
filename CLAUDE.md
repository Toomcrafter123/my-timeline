# CLAUDE.md

## Project Overview

**My Life Timeline** — A single-page web application that renders an interactive, horizontally scrollable timeline of life events. Built with vanilla HTML, CSS, and JavaScript (no frameworks, no dependencies, no build system).

## Repository Structure

```
my-timeline/
└── index.html    # Entire application (HTML + CSS + JS in one file)
```

This is a single-file application. All markup, styles, and logic live in `index.html`.

## Architecture

### Technology Stack
- **HTML5** — semantic structure, modal forms
- **CSS3** — dark theme (#000 background, #ff0000 accents), animations, flexbox, media queries
- **Vanilla JavaScript** — DOM manipulation, event handling, localStorage API
- No frameworks, libraries, bundlers, or package managers

### Key Components (all within `index.html`)

| Section | Lines (approx) | Purpose |
|---------|----------------|---------|
| `<style>` | 7–411 | All CSS including responsive breakpoints at 768px |
| HTML body | 413–458 | Timeline viewport, modal form for add/edit |
| `<script>` | 460–1002 | Application logic, event management, rendering |

### Application State
- **`events`** — Array of event objects `{ id, date, title, description, image }`
- **`zoomFactor`** — Current zoom level (0.5–5x range)
- **`currentViewPosition`** — Horizontal scroll offset in pixels
- **`pixelsPerDay`** — Base scale: 0.5 pixels per day

### Data Flow
1. On load: reads events from `localStorage('timelineEvents')`, falls back to demo data
2. Events are sorted by date and rendered as positioned DOM elements
3. User changes (add/edit) save to localStorage and re-render the timeline

### Core Functions
- `renderTimeline()` — Clears and rebuilds all DOM elements (year markers, month markers, event markers, current-time indicator)
- `setupDragAndZoom()` — Registers mouse drag, touch drag, scroll wheel zoom, and pinch zoom handlers
- `saveEvent()` — Validates form, creates/updates event, persists to localStorage
- `calculateAgeAtEvent(birthDate, eventDate)` — Computes age display string using first event as birth date
- `centerOnToday()` — Scrolls viewport to center on the current date

### UI Interactions
- **Pan**: Click-drag (mouse) or swipe (touch) to scroll horizontally
- **Zoom**: Mouse wheel or pinch gesture; range 0.5x–5x
- **Add event**: Click the red `+` button (bottom-left)
- **Edit event**: Double-click an event dot
- **View details**: Hover over an event dot to show its card
- **Close modal**: Click outside or press Cancel

## Development Workflow

### Running Locally
No build step required. Open `index.html` directly in a browser:
```bash
# Any simple HTTP server works:
python3 -m http.server 8000
# Then open http://localhost:8000
```

### Testing
There is no test suite. Verify changes manually by opening `index.html` in a browser.

### Linting / Formatting
No linter or formatter is configured. Maintain the existing code style:
- 4-space indentation in HTML/CSS
- 8-space indentation in JavaScript (within `<script>` tag, relative to file)
- Template literals for HTML generation in JS
- `camelCase` for function and variable names

## Conventions

### Code Style
- All code lives in a single `index.html` file — do not split into separate files unless explicitly requested
- CSS uses class selectors (no IDs for styling); IDs are used for JS element access
- JavaScript uses `var`-free style (`let`/`const`) and traditional `function` declarations (no arrow functions for top-level functions)
- Event handling uses both inline `onclick` attributes (for the add button) and `addEventListener` (for drag/zoom)
- Colors: background `#000000`, primary accent `#ff0000`, text `#ffffff`, muted text `#666`–`#999`

### Data Model
Each event object:
```js
{
    id: Number,        // Date.now() for new events, sequential integers for demo data
    date: String,      // "YYYY-MM-DD" format
    title: String,     // Required
    description: String, // Optional
    image: String|null   // Base64 data URL or null
}
```

### Important Behaviors
- The first event in chronological order is treated as the **birth date** for age calculations
- The timeline automatically extends 1 year past the latest event or today (whichever is later)
- Images are stored as base64 data URLs in localStorage (be mindful of storage limits)
- Demo data loads only on first visit (when no localStorage data exists)

## Common Tasks

### Adding a new event field
1. Add the field to the `demoEvents` array objects
2. Add a form input in the modal HTML
3. Read the field in `saveEvent()`
4. Render it in the event card template inside `renderTimeline()`

### Changing the visual theme
- All colors are defined as inline values in the `<style>` block — there are no CSS variables
- Key colors: `#000000` (background), `#ff0000` (accent/dots/borders), `#00ff41` (background watermark)

### Modifying zoom behavior
- Zoom range is hardcoded in the wheel/pinch handlers: `Math.max(0.5, Math.min(5, ...))`
- Base scale is `pixelsPerDay = 0.5`
