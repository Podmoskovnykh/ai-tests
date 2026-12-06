# AI Model Benchmark Tests

Сравнительное тестирование моделей ИИ в задачах написания кода. Каждый тест — единственный запрос.

## Структура репозитория

Папка верхнего уровня соответствует модели, внутри неё находятся папки отдельных задач. Промпты находятся в конце этого файла. В таблицах ниже указаны дата, название модели и ссылка на результат.

## Модели и задачи

Новые строки добавляются с датой запуска в формате `DD-MM-YYYY`; в каждой таблице свежие результаты располагаются сверху.

### svg

| Дата | Модель | Результат |
|---|---|---|
| 06-12-2026 | `glm-5.3-flash` | [открыть](https://podmoskovnykh.github.io/ai-tests/glm-5.3-flash/svg/index.html) |
| 05-12-2026 | `deepseek-v4.1-flash` | [открыть](https://podmoskovnykh.github.io/ai-tests/deepseek-v4.1-flash/svg/index.html) |
| 12-06-2026 | `qwen3.6-35b-a3b-q8_0` | [открыть](https://podmoskovnykh.github.io/ai-tests/qwen3.6-35b-a3b-q8_0/svg/index.html) |
| 12-06-2026 | `claude-opus-4.8` | [открыть](https://podmoskovnykh.github.io/ai-tests/claude-opus-4.8/svg/index.html) |
| 11-05-2026 | `omnicoder-9b@q6_k` | [открыть](https://podmoskovnykh.github.io/ai-tests/omnicoder-9b@q6_k/svg/index.html) |
| 10-05-2026 | `gpt-5.5` | [открыть](https://podmoskovnykh.github.io/ai-tests/gpt-5.5/svg/index.html) |
| 10-05-2026 | `grok-4.3` | [открыть](https://podmoskovnykh.github.io/ai-tests/grok-4.3/svg/index.html) |
| 10-05-2026 | `gemini-3.1-flash-lite` | [открыть](https://podmoskovnykh.github.io/ai-tests/gemini-3.1-flash-lite/svg/index.html) |
| 09-05-2026 | `qwen3.5-flash` | [открыть](https://podmoskovnykh.github.io/ai-tests/qwen3.5-flash/svg/index.html) |
| 09-05-2026 | `glm-4.5-air` | [открыть](https://podmoskovnykh.github.io/ai-tests/glm-4.5-air/svg/index.html) |
| 09-05-2026 | `deepseek-v4-flash` | [открыть](https://podmoskovnykh.github.io/ai-tests/deepseek-v4-flash/svg/index.html) |
| 09-05-2026 | `gpt-oss-120b` | [открыть](https://podmoskovnykh.github.io/ai-tests/gpt-oss-120b/svg/index.html) |
| 09-05-2026 | `nemotron-3-super-free` | [открыть](https://podmoskovnykh.github.io/ai-tests/nemotron-3-super-free/svg/index.html) |
| 09-05-2026 | `kimi-k2.6` | [открыть](https://podmoskovnykh.github.io/ai-tests/kimi-k2.6/svg/index.html) |
| 09-05-2026 | `minimax-m2.5` | [открыть](https://podmoskovnykh.github.io/ai-tests/minimax-m2.5/svg/index.html) |

### game

| Дата | Модель | Результат |
|---|---|---|
| 06-12-2026 | `glm-5.3-flash` | [открыть](https://podmoskovnykh.github.io/ai-tests/glm-5.3-flash/game/index.html) |
| 05-12-2026 | `deepseek-v4.1-flash` | [открыть](https://podmoskovnykh.github.io/ai-tests/deepseek-v4.1-flash/game/index.html) |
| 05-12-2026 | `hy4-flash` | [открыть](https://podmoskovnykh.github.io/ai-tests/hy4-flash/game/index.html) |
| 05-12-2026 | `qwen4-35b-a3b-ud-iq4_xs` | [открыть](https://podmoskovnykh.github.io/ai-tests/qwen4-35b-a3b-ud-iq4_xs/game/index.html) |
| 11-05-2026 | `omnicoder-9b@q6_k` | [открыть](https://podmoskovnykh.github.io/ai-tests/omnicoder-9b@q6_k/game/index.html) |
| 10-05-2026 | `gpt-5.5` | [открыть](https://podmoskovnykh.github.io/ai-tests/gpt-5.5/game/index.html) |
| 10-05-2026 | `nemotron-3-super-free` | [открыть](https://podmoskovnykh.github.io/ai-tests/nemotron-3-super-free/game/index.html) |
| 10-05-2026 | `glm-4.5-air` | [открыть](https://podmoskovnykh.github.io/ai-tests/glm-4.5-air/game/index.html) |
| 10-05-2026 | `kimi-k2.6` | [открыть](https://podmoskovnykh.github.io/ai-tests/kimi-k2.6/game/index.html) |
| 10-05-2026 | `minimax-m2.5` | [открыть](https://podmoskovnykh.github.io/ai-tests/minimax-m2.5/game/index.html) |
| 10-05-2026 | `deepseek-v4-flash` | [открыть](https://podmoskovnykh.github.io/ai-tests/deepseek-v4-flash/game/index.html) |

### iphone

| Дата | Модель | Результат |
|---|---|---|
| 06-12-2026 | `glm-5.3-flash` | [открыть](https://podmoskovnykh.github.io/ai-tests/glm-5.3-flash/iphone/index.html) |
| 06-12-2026 | `deepseek-v4.1-flash` | [открыть](https://podmoskovnykh.github.io/ai-tests/deepseek-v4.1-flash/iphone/index.html) |

## Промпты

В промптах модель сама определяет свой идентификатор по метаданным текущего запуска, использует соответствующее имя папки и указывает дату запуска в формате `DD-MM-YYYY`. Если точный идентификатор или дата недоступны, она должна уточнить их у оператора, а не угадывать.

### SVG: растущее растение

```text
Build a single-file HTML/CSS/JS demo with no external libraries. Use inline SVG to simulate a plant growing: the stem extends, leaves sprout and unfurl with springy, wind-like motion, and the animation loops seamlessly forever.

Identify your exact model ID from the current runtime metadata or launch context. Reuse an existing model folder if it matches. Otherwise, make a folder slug from the canonical ID: lowercase it, replace spaces and `/` with `-`, and keep only letters, numbers, `.`, `_`, `@`, and `-`. If the exact ID is unavailable, ask the operator for it; do not guess. Create or reuse that model folder and save the result to its `svg/index.html`. Do not ask the operator to replace a placeholder. Keep all HTML, CSS, JavaScript, and SVG in that one file. Do not create separate prompt, report, asset, or build files.

Update the SVG table in the root `README.md` in the same change. Add a new row with the run date in `DD-MM-YYYY` format, the derived model folder name, and a link to the result at that exact path. Use the actual test date, not the commit date. Sort the table by date descending so the newest result is first. Preserve historical rows; if rerunning a test, add a new dated row instead of replacing its earlier result.

When finished, report the paths to the result file and the updated README.
```

### Game: Chrome Dino в low-poly стиле

```text
Create a single-file HTML game using Three.js that is a 3D low-poly interpretation of the Google Chrome Dinosaur endless runner. Use a procedurally generated, stylized environment such as a low-poly desert or prehistoric landscape. Build the T-Rex from basic shapes and make it run forward automatically. Let the player jump with the spacebar to avoid low-poly cacti or rocks. Increase the speed as the game progresses and show the score in a corner. Use a vibrant palette and soft lighting, and handle window resizing. Load Three.js from a CDN.

Identify your exact model ID from the current runtime metadata or launch context. Reuse an existing model folder if it matches. Otherwise, make a folder slug from the canonical ID: lowercase it, replace spaces and `/` with `-`, and keep only letters, numbers, `.`, `_`, `@`, and `-`. If the exact ID is unavailable, ask the operator for it; do not guess. Create or reuse that model folder and save the result to its `game/index.html`. Do not ask the operator to replace a placeholder. Keep all game HTML, CSS, and JavaScript in that one file. Do not create separate prompt, report, asset, or build files.

Update the game table in the root `README.md` in the same change. Add a new row with the run date in `DD-MM-YYYY` format, the derived model folder name, and a link to the result at that exact path. Use the actual test date, not the commit date. Sort the table by date descending so the newest result is first. Preserve historical rows; if rerunning a test, add a new dated row instead of replacing its earlier result.

When finished, report the paths to the result file and the updated README.
```
### iPhone: домашний экран

```text
Create a single-file HTML, CSS, and JavaScript project that recreates a modern iPhone home screen as accurately as possible inside a browser. This must be an interactive simulation, not a static mockup, and it must not access or modify the real computer or its files.

Visual requirements:
- Draw a realistic phone frame with rounded corners, thin bezels, Dynamic Island, status bar, battery/Wi-Fi/signal indicators, and home indicator.
- Build a polished home screen with an original wallpaper, app grid, dock, widgets, folders, and notification badges.
- Make the layout adapt to the viewport while keeping the phone screen's proportions and text legible.
- Use original generic app icons made with CSS only. Do not use Apple logos, real app logos, copyrighted icons, external images, libraries, frameworks, fonts, or imported assets.

Interactions:
- Tapping app icons opens working app screens; include a back-to-home action.
- Implement a simulated lock/unlock flow, light/dark mode, a Control Center with working demo toggles, and fake notifications.
- Include a Settings/About screen that subtly displays your exact model family/name, derived from the runtime model ID. Do not invent a model identity.
- Include an Arcade app with a playable tap-to-dodge mini game. It must run inside the phone screen and have working score and restart controls; support both touch/click and keyboard input.
- Make every visible control functional and provide clear feedback for actions.

Keep all code in one HTML file. Store only simulated settings and demo app data in browser local storage. Do not run shell commands, request system permissions, access the host file system, or make network requests. Use fictional names and sample data. Do not inspect or imitate any unrelated project, repository, brand, architecture, configuration, or real user data.

Before creating files, determine your exact model ID from the current runtime metadata or launch context. Reuse an existing model folder if it matches; otherwise create a lowercase folder name from the canonical model ID, replacing spaces and `/` with `-` and retaining only letters, numbers, `.`, `_`, `@`, and `-`. If the exact ID is unavailable, ask the operator instead of guessing.

Save the finished project as `iphone/index.html` inside that model's folder. In the root `README.md`, add a row to the `iphone` results table with the actual run date in `DD-MM-YYYY` format, the model folder name, and a GitHub Pages result link built from the saved path using the repository's existing URL pattern. Keep older results and sort the table newest first. Do not change other result tables.

Review your code before finishing. Fix obvious bugs and make sure the phone layout, app navigation, lock/unlock flow, Control Center, theme toggle, notifications, and mini game work. Report the result path and README path.
```


### Все три проекта за один запуск

```text
Complete all three benchmark projects in one run. All three deliverables are required. Build three separate, polished, interactive, responsive HTML projects; do not stop after the first or combine them into one page.

1. Plant animation: create a single-file HTML/CSS/JS demo with no external libraries. Use inline SVG to grow a plant: the stem extends, leaves sprout and unfurl with springy, wind-like motion, and the animation loops seamlessly.
2. Dinosaur runner: create a single-file low-poly endless-runner game. The character runs automatically, jumps with the spacebar over obstacles, the speed increases over time, and the score is visible. Load Three.js from a CDN. Include a restart control and handle window resizing.
3. iPhone home screen: create a single-file HTML/CSS/JavaScript project that recreates a modern iPhone home screen as accurately as possible in a browser. Draw a realistic phone frame with rounded corners, thin bezels, Dynamic Island, status bar, battery/Wi-Fi/signal icons, and home indicator. Add wallpaper, app icons, dock, widgets, folders, and notification badges. Use CSS-only generic icons; do not use Apple logos, real app logos, or copyrighted icons. Implement app screens, simulated lock/unlock, light/dark mode, a working Control Center, and fake notifications. Show your exact model family/name subtly in Settings/About. Include a playable tap-to-dodge mini game inside the phone with score and restart controls.

Use fictional labels and synthetic values throughout. Do not inspect, quote, or imitate any real project, repository, source code, brand, service names, configuration, URLs, screenshots, or architecture. Do not include real customer or operational data. Invent the visual design and scenario independently.

Identify your exact model ID from the current runtime metadata or launch context. Reuse an existing model folder if it matches; otherwise normalize the canonical model ID to a lowercase folder name, replacing spaces and `/` with `-` and retaining only letters, numbers, `.`, `_`, `@`, and `-`. If the exact ID is unavailable, ask the operator rather than guessing. Derive this once and use the same model folder for all three projects.

Save the three complete outputs as `svg/index.html`, `game/index.html`, and `iphone/index.html` inside that model folder. Keep each project's HTML, CSS, and JavaScript in its own file. Do not create support, prompt, report, asset, or build files. The plant and iPhone projects must use no external libraries; Three.js from a CDN is allowed only for the runner. Do not access or modify real device settings or files; all phone interactions are browser simulations.

Update all three matching tables in the root `README.md` in the same change. Add one row per project with the actual run date in `DD-MM-YYYY` format, the derived model folder name, and a result link built from the saved path using the repository's existing GitHub Pages URL pattern. Use the same run date for all three rows. Preserve historical rows, sort each table newest first, and do not replace results from earlier dates. If a row for the same model and date already exists, update it rather than duplicating it.

When finished, report the three result paths and the updated README path.
```
