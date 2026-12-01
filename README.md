# To-Do · Today

A simple to-do list web page for the Senior Capstone Project.
A warm, minimal to-do list page: tasks are grouped by morning / afternoon / done, and users can add tasks and set priorities.

## What it does

* Grouped task list: Morning / Afternoon / Done sections
* Priority colors on the left edge of each card — pink = High, yellow = Medium, green = Low
* Add a task with a priority selector (High / Medium / Low)
* Click the front circle to delete a task; restore it from the Trash section
* Tasks are saved in the browser, so they stay after refresh
* Today's date is filled in automatically

## How to use

1. Open `index.html` in a browser.
2. Type a task, pick a priority, click **Add**.
3. New tasks appear at the top under "Today".
4. Click the circle in front of a task to delete it; in the Trash section, click the circle again to restore it.

## Version history

* **v1.0 — Static UI draft**: warm paper background, white rounded task cards, priority shown by colored left borders (High = pink, Medium = yellow, Low = green).
* **v1.1 — Grouped layout**: tasks organized into Morning / Afternoon / Done sections with group headings.
* **v2.0 — Add tasks**: input box plus priority selector; new tasks are saved to localStorage and survive a page refresh.
* **v2.1 — Delete & restore**: click the circle in front of a task to move it to the Trash section; click the circle again in Trash to restore it.
* **v2.2 — Interaction polish**: delete/restore unified on the front circle, more compatible inline event handlers, stale cache cleaned up, README improved.

## Tech stack

* **HTML5** — page structure (form, task list, group headings)
* **CSS3** — warm minimal styling, card layout, priority colors and responsive layout
* **JavaScript (ES5, vanilla, useAI)** — task rendering, add / delete / restore interactions and event handling
* **localStorage** — browser-side persistence so tasks remain after refresh
