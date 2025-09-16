# Master Timetable — 2024/2025 (Lewis Matheri)

## Overview
This project is a **digital recreation of the 2024/2025 master timetable**.  
It uses **HTML tables** for structure and **CSS** for styling. The layout reproduces time slots, year groups, breaks, lunch periods, and after-school activities.


## Project Files
- **timeTable.html** → Main HTML file containing the timetable.
- **timeTable.css** → Stylesheet for formatting, colors, and responsive behavior.
- **timetable_preview.png** → Screenshot of the timetable (for reference).
- **README.md** → Documentation and project guidelines.


## Features
- Semantic HTML with `<table>`, `<thead>`, `<tbody>`, `<th>`, and `<td>`.
- Accessible markup:
  - Table caption and descriptive text.
  - Proper `scope="col"` and `scope="row"` on headers.
  - Merged cells (`rowspan`/`colspan`) for Break, Lunch, Clubs, Games, etc.
- Clear visual cues:
  - **Breaks** → Yellow background  
  - **Lunch** → Green background  
  - **Activities** (clubs, games, assemblies) → Blue/Red highlights  
- Responsive adjustments for smaller screens and print.


## Accessibility
- **Screen reader support**: Uses headers and captions for better navigation.  
- **Color + text labels**: Information is not conveyed by color alone (cells always have text like “Break”, “Lunch”).  
- **Keyboard friendly**: Pure HTML/CSS, no scripts required.  

**Timetable image:**
> "Photograph of a printed master timetable for the 2024/2025 academic year showing days Monday to Friday, periods from 8:00 to 16:00, rows for Year 7 to Year 11, with merged cells for break, lunch, and activities."

