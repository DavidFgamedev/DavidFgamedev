## David Fernandez

**Gameplay Engineer** · Unreal Engine 5, C++ and Blueprints · San Diego, CA

I built [Chale's Tribute](https://davidfgamedev.itch.io/chales-tribute), a third-person hack and slash, solo in Unreal Engine 5. The Windows build is playable.

- Combat in C++ and Blueprints as separate character component classes: freeflow melee with combo chains and input buffering, counterattacks, finishers, special skills, projectiles, dash and target lock
- Enemy AI and a flying companion on separate behavior trees
- Wave encounters scripted in Blueprint, covered in [the case study](https://davidfgamedev.vercel.app/work/chales-tribute)
- [Editor tools](https://github.com/DavidFgamedev/DemoTitle/tree/main/UE5mix/PythonScripts) against Unreal's Python API

Also a **QA Engineer and SDET**, with seven years in QA and production at 2K and Sony PlayStation Studios. QA screen credits: The Last of Us Part II, Demon's Souls Remake, Borderlands 3.

---

**Test and quality engineering.** The full testing lifecycle in AAA production: test case
design, regression discipline, and accessibility testing. Validated internal tooling for
Sony's QA tools team, reading source to verify implementation against requirements and
authoring the validation reports.

**Automation and tooling.** Worked with Sony's QA tools team to automate portions of bug
reporting, which cut duplicate issues 15% in the first quarter. Automated test case generation and reuse across release SKUs in
TestRail, removing duplicated authoring across concurrent platform and territory passes.

**Live service operations.** PlayStation Classics, a live subscription service for
PlayStation online users: UI and gameplay work across 140+ retro titles, and the annotated
verification documentation the program's release sign-off depended on.

**Test engineering, in public.** [**site-gates**](https://github.com/DavidFgamedev/site-gates)
is four CI gates for a static site build, with 55 tests, a passing and a failing fixture
for every gate, and a job that fails the build if a failing fixture ever stops failing. The
newest drives Playwright: it fails one file at a time and confirms the page never goes blank.
[**game-qa**](https://github.com/DavidFgamedev/game-qa) is automated QA for browser games:
zero-dependency static checks, plus a Playwright suite that catches what source cannot,
whether the game throws on load, whether a control does anything, and whether the win and
lose states are reachable.
[**api-qa**](https://github.com/DavidFgamedev/api-qa) covers the service layer: Jest
contract tests and a Postman collection run through Newman against a small game-services
API, with a deliberately drifted build as the failing fixture.
[**data-qa**](https://github.com/DavidFgamedev/data-qa) validates gameplay data tables in
Python: pytest and Hypothesis checks for schema, value ranges, cross-table references and
balance invariants, with a broken table as the failing fixture for every check.

Fluent in English and Spanish, written and spoken.

[Portfolio](https://davidfgamedev.vercel.app) · [Phantoma Games](https://phantomagames.com) · [LinkedIn](https://linkedin.com/in/davidfgamedev)
