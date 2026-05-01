# Kanban Project

## Business Requirements

- Build an MVP Kanban web app focused on one board only.
- The app includes exactly 5 columns on that board.
- Column names are editable by the user.
- Each card includes only two fields: `title` and `details`.
- Users can drag and drop cards between columns.
- Users can add a card to any column and delete any existing card.
- The app loads with dummy data pre-populated on first render.
- Out of scope for MVP: archive, search, filtering, advanced workflows, and any extra features.
- Prioritize a slick, professional UI/UX while keeping functionality intentionally simple.

## Technical Details

- Implemented as a modern NextJS app, client rendered
- The NextJS app should be created in a subdirectory `frontend`
- No persistence
- No user management for the MVP
- Use popular libraries
- As simple as possible but with an elegant UI

## Color Scheme

- Accent Yellow: `#ecad0a` - accent lines, highlights
- Blue Primary: `#209dd7` - links, key sections
- Purple Secondary: `#753991` - submit buttons, important actions
- Dark Navy: `#032147` - main headings
- Gray Text: `#888888` - supporting text, labels

## Strategy

1. Write plan with success criteria for each phase to be checked off. Include project scaffolding, including .gitignore, and rigorous unit testing.
2. Execute the plan ensuring all critiera are met
3. Carry out extensive integration testing with Playwright or similar, fixing defects
4. Only complete when the MVP is finished and tested, with the server running and ready for the user

## Coding standards

1. Use latest versions of libraries and idiomatic approaches as of today
2. Keep it simple - NEVER over-engineer, ALWAYS simplify, NO unnecessary defensive programming. No extra features - focus on simplicity.
3. Be concise. Keep README minimal. IMPORTANT: no emojis ever
