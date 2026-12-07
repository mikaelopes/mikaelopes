### Hi, I'm Mikael 👋

**Senior QA Engineer / SDET**: test automation, CI quality gates and LLM evaluation. Based in Fortaleza, Brazil, working remotely with US teams.

- 🧪 QA since 2020. For the last ~3 years I have been the QA engineer at a US SaaS company. I built its desktop app smoke suite from scratch in Playwright: **120 cases that save ~3 h of manual testing per weekly release**
- 🔌 1 year in China testing firmware and software for smart energy meters, including debugging tools for their mesh network
- 🤖 These days I'm working on **how to test AI features**: grounding, hallucinations, prompt injection and LLM-as-judge pipelines

---

#### Featured work

| Project | What it shows |
|---|---|
| [**llm-eval-lab**](https://github.com/mikaelopes/llm-eval-lab) | Layered testing of a RAG chatbot: deterministic tests → promptfoo (functional, grounding, red team) → DeepEval metrics, all in CI |
| [**figma-vs-production**](https://github.com/mikaelopes/figma-vs-production) | Automated design QA: Playwright capture + tolerant visual diff that flags where the live page drifted from Figma |
| [**parabank-automation**](https://github.com/mikaelopes/parabank-automation) | Playwright + TypeScript UI/API suite: page objects, API-driven setup, contract checks, AI-assisted test authoring, report on Pages |
| [**sprout-patrol**](https://github.com/mikaelopes/sprout-patrol) | A mobile game I shipped with a real regression gate: golden saves, a privacy network check, a photosensitivity flash test and bot players for balancing |
| [**puzzle-games**](https://github.com/mikaelopes/puzzle-games) · [play](https://mikaelopes.github.io/puzzle-games/) · [QA dashboard](https://mikaelopes.github.io/puzzle-games/qa/) | 21 logic and word puzzles generated in the browser, from Sudoku and Kakuro to Battleship solitaire, Calcudoku, a no-guess Minesweeper and Sete Letras, with solutions checked by solvers; daily streaks, achievements and challenge-a-friend links; Google sign-in with progress sync on Firebase. Tested in layers on every push: fast-check properties, golden levels, Firestore rules and sign-in on the emulators, a bot that wins every game using only the hints on desktop and phone, axe-core WCAG 2.1 AA and performance budgets, published as a QA dashboard before each deploy |
| [**autolauncher**](https://github.com/mikaelopes/autolauncher) | Kotlin/Compose launcher for Android car head units, with a signed release pipeline in GitHub Actions |

#### Toolbox

`Playwright` `TypeScript` `Python` `pytest` `promptfoo` `DeepEval` `GitHub Actions` `REST/API testing` `Kotlin` `C#`

#### How I work

I test for risk, not for coverage numbers. I automate the boring parts (lately with AI doing the boilerplate) and keep human judgment on what's worth testing and why.
