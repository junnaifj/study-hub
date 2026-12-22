# Study Hub agent rules

## Clean Today page (standing rule)

Keep the Study Hub Today page clear and clean every time.

1. Never show buttons or rows on Today that link to an already-completed / 0-due flashcard screen. `app.js` must hide any `cards` task whose due + allowed-fresh count is 0, exclude hidden 0-due tasks from the Today progress denominator, and never mark them as skipped in Copy summary.
2. In `data/today.json`, combine each language's flashcard tags into **at most one `cards` task per language**. Never split one language into multiple card-task buttons, and never add a duplicate `cards` task at the end of a lesson.

## Dark mode / UI

Dark mode is the default theme. Keep Study Hub in a clean dark theme by default, even when the device OS is in light mode, with matching `theme-color` and `color-scheme: dark`.

Approved theme:

- Default theme is obsidian dark glass (`#09090B`) with twilight violet / smoky lavender accents (`#6E5BB8` / `#7C6AC4` / `#B8ACF5`).
- Top-bar capsule toggle switches to warm paper light mode (`#F5F4EF`) with botanical sage green accents (`#3B6B58` / `#467A65`).
- Keep Reading typography compact (`15px` `.passage-text`, `16.5px` reading heading, `13px` glosses).
