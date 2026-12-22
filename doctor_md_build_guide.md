# Mystery Deduction Game — AI Build Guide
Use this reusable prompt blueprint to build a browser-based, point-deduction mystery game modeled after Doctor.md.
## 1. Game Brief (Fill This In First)
- Game Title: [e.g., Doctor.md]
- Tagline: [e.g., Patients can lie. Symptoms don't.]
- Theme / Domain: [e.g., Medical mystery diagnosis / Startup post-mortem / Detective case files]
- Target Audience: [e.g., Medical students and trivia fans]
- Number of Cases: [e.g., 12 cases, ordered from approachable to difficult]
- Visual Aesthetic: [e.g., Clean clinical markdown dossier look, off-white background, monospace file tabs, custom mascot illustration]
## 2. Core Layout & UI Components
- Header: Display the game title, a small mascot or icon, and the one-line tagline.
- Live Scoreboard Bar: Show Case: X/12, Case points: 100, and Total score: 0 at the top of the play area.
- Case Dossier Viewer: Present each mystery using clean, scannable markdown-style cards (one for patient background and one for presenting clues).
- Action Controls: Primary text input and Diagnose submit button, secondary clue buttons for Run more tests (-10 pts) and Ask for a hint (-20 pts), plus Give up and Next patient buttons.
- Footer: Include a witty, domain-appropriate disclaimer.
## 3. Game Mechanics & Scoring Logic
- Point Pool: Every case starts at 100 points.
- Clue Deductions: Clicking Run more tests deducts 10 points and adds new lab details. Clicking Ask for a hint deducts 20 points and shows a high-level clue. Disable clue buttons once revealed or if points drop too low.
- Answer Validation: Accept both exact names and common synonyms or abbreviations so players aren't penalized for minor spelling differences.
- Resolution Screen: When a player guesses right or clicks Give up (0 points), reveal the answer with a short explanation of why the clues pointed to it before loading the next case.
## 4. Instructions for the AI Builder
1. Read the Game Brief above and propose a 12-case outline with progressive difficulty before generating the full app.
2. Keep all game state, scoring, and case data client-side so the app runs instantly with zero external API keys or backend databases required.
3. Make the layout mobile-friendly with clear visual feedback whenever points are deducted or a case is solved.
