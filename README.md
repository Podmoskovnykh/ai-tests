# AI Model Benchmark Tests

Сравнительное тестирование моделей ИИ в задачах написания кода. Каждый тест запускается одним промптом. Ответ на вопрос о данных для README и путей относится к тому же запуску.

## Структура репозитория

Путь результата: для облачных моделей — `<категория>/<модель>/<effort>/<проект>/index.html`, для локальных моделей — `local/<модель>/<квантизация>/<effort>/<проект>/index.html`. Категории верхнего уровня: `claude`, `gpt`, `gemini`, `china` (DeepSeek, GLM, Hy, Kimi, MiniMax, Qwen, Step и др.), `local`, а также отдельные папки для остальных семейств (`grok`, `nemotron`). Внутри вкладки модели результаты сгруппированы по effort (а для локальных моделей — сначала по квантизации, затем по effort), и каждая группа свернута. Оператор выставляет effort при запуске. Промпт использует сообщённое значение для README и пути результата. Для старых результатов без значения и новых запусков, где оператор явно подтвердил его отсутствие, используется папка `unspecified`. Промпты находятся в конце файла; архив свернут.

## Результаты по моделям

Облачные модели сгруппированы по базовым тарифам OpenRouter, локальные — в отдельной секции без ценового уровня. Для облачных моделей показатель равен цене за 1 млн входных плюс цене за 1 млн выходных токенов.


### Бюджетный уровень (≤ $1.00)

<details>
<summary><code>glm-5.3-flash</code></summary>

Тариф OpenRouter (точное совпадение модели `z-ai/glm-5.3-flash`, «Z.ai: GLM 5.3 Flash»): $0.0356/M вход + $0.0815/M выход = $0.1171 за 1 млн входных + 1 млн выходных токенов ([карточка модели](https://openrouter.ai/z-ai/glm-5.3-flash)).

<details>
<summary>Effort: max</summary>

- **07-12-2026 · Аквариум** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/glm-5.3-flash/max/aquarium/index.html)

- **07-12-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/glm-5.3-flash/max/game/index.html)

- **07-12-2026 · iPhone** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/glm-5.3-flash/max/iphone/index.html)

</details>

</details>

<details>
<summary><code>hy4-flash</code></summary>

Тариф OpenRouter (точное совпадение модели `tencent/hy4-flash`, «Tencent: Hy4 flash»): $0.07/M вход + $0.281/M выход = $0.351 за 1 млн входных + 1 млн выходных токенов ([карточка модели](https://openrouter.ai/tencent/hy4-flash)).

<details>
<summary>Effort: high</summary>

- **07-12-2026 · Аквариум** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/hy4-flash/high/aquarium/index.html)

- **07-12-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/hy4-flash/high/game/index.html)

- **07-12-2026 · iPhone** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/hy4-flash/high/iphone/index.html)

</details>

</details>

<details>
<summary><code>deepseek-v4.1-flash</code></summary>

Тариф OpenRouter (DeepSeek V4.1 Flash 1017): $0.02/M вход + $0.20/M выход = $0.22 за 1 млн входных + 1 млн выходных токенов ([карточка модели](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017)).

<details>
<summary>Effort: max</summary>

- **07-12-2026 · Аквариум** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/deepseek-v4.1-flash/max/aquarium/index.html)

- **07-12-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/deepseek-v4.1-flash/max/game/index.html)

- **07-12-2026 · iPhone** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/deepseek-v4.1-flash/max/iphone/index.html)

</details>

</details>

<details>
<summary><code>gpt-6-luna</code></summary>

Тариф OpenRouter: $0.10/M вход + $0.50/M выход = $0.60 за 1 млн входных + 1 млн выходных токенов ([карточка модели](https://openrouter.ai/openai/gpt-6-luna)).

<details>
<summary>Effort: low</summary>

- **06-12-2026 · Аквариум** — [открыть](https://podmoskovnykh.github.io/ai-tests/gpt/gpt-6-luna/low/aquarium/index.html)

- **06-12-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/gpt/gpt-6-luna/low/game/index.html)

- **06-12-2026 · iPhone** — [открыть](https://podmoskovnykh.github.io/ai-tests/gpt/gpt-6-luna/low/iphone/index.html)

</details>

<details>
<summary>Effort: xhigh</summary>

- **06-12-2026 · Аквариум** — [открыть](https://podmoskovnykh.github.io/ai-tests/gpt/gpt-6-luna/xhigh/aquarium/index.html)
  - После первого запуска аквариум не загрузился из-за ошибки JavaScript. Исправление потребовало дополнительного промпта.

- **06-12-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/gpt/gpt-6-luna/xhigh/game/index.html)

- **06-12-2026 · iPhone** — [открыть](https://podmoskovnykh.github.io/ai-tests/gpt/gpt-6-luna/xhigh/iphone/index.html)

</details>

</details>

### Средний уровень ($1.00 < score ≤ $10.00)

<details>
<summary><code>gemini-4-hydrogen</code></summary>

Тариф OpenRouter (точное совпадение модели `google/gemini-4-hydrogen`, «Google: Gemini 4 Hydrogen»): $1.50/M вход + $7.50/M выход = $9.00 за 1 млн входных + 1 млн выходных токенов ([карточка модели](https://openrouter.ai/google/gemini-4-hydrogen)).

<details>
<summary>Effort: high</summary>

- **07-12-2026 · Аквариум** — [открыть](https://podmoskovnykh.github.io/ai-tests/gemini/gemini-4-hydrogen/high/aquarium/index.html)

- **07-12-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/gemini/gemini-4-hydrogen/high/game/index.html)

- **07-12-2026 · iPhone** — [открыть](https://podmoskovnykh.github.io/ai-tests/gemini/gemini-4-hydrogen/high/iphone/index.html)

</details>

</details>

<details>
<summary><code>step-5</code></summary>

Тариф OpenRouter: $1.00/M вход + $2.70/M выход = $3.70 за 1 млн входных + 1 млн выходных токенов ([карточка модели](https://openrouter.ai/stepfun/step-5)).

<details>
<summary>Effort: high</summary>

- **06-12-2026 · Аквариум** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/step-5/high/aquarium/index.html)

- **06-12-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/step-5/high/game/index.html)

- **06-12-2026 · iPhone** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/step-5/high/iphone/index.html)

</details>

</details>

<details>
<summary><code>minimax-m4</code></summary>

Тариф OpenRouter: $0.80/M вход + $3.10/M выход = $3.90 за 1 млн входных + 1 млн выходных токенов ([карточка модели](https://openrouter.ai/minimax/minimax-m4)).

<details>
<summary>Effort: high</summary>

- **06-12-2026 · Аквариум** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/minimax-m4/high/aquarium/index.html)

- **06-12-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/minimax-m4/high/game/index.html)

- **06-12-2026 · iPhone** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/minimax-m4/high/iphone/index.html)

</details>

</details>


<details>
<summary><code>gpt-6.1 terra</code></summary>

Тариф OpenRouter: $1.00/M вход + $5.00/M выход = $6.00 за 1 млн входных + 1 млн выходных токенов ([карточка модели](https://openrouter.ai/openai/gpt-6.1-terra)).

<details>
<summary>Effort: ultra</summary>

- **06-12-2026 · Аквариум** — [открыть](https://podmoskovnykh.github.io/ai-tests/gpt/gpt-6.1-terra/ultra/aquarium/index.html)

- **06-12-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/gpt/gpt-6.1-terra/ultra/game/index.html)

- **06-12-2026 · iPhone** — [открыть](https://podmoskovnykh.github.io/ai-tests/gpt/gpt-6.1-terra/ultra/iphone/index.html)

</details>

</details>

<details>
<summary><code>nemotron-3-ultra</code></summary>

Тариф OpenRouter (точное совпадение модели `nvidia/nemotron-3-ultra-550b-a55b`, «NVIDIA: Nemotron 3 Ultra»): $0.25/M вход + $2.00/M выход = $2.25 за 1 млн входных + 1 млн выходных токенов ([карточка модели](https://openrouter.ai/nvidia/nemotron-3-ultra-550b-a55b)).

<details>
<summary>Effort: high</summary>

- **08-12-2026 · Аквариум** — [открыть](https://podmoskovnykh.github.io/ai-tests/nemotron/nemotron-3-ultra/high/aquarium/index.html)

- **08-12-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/nemotron/nemotron-3-ultra/high/game/index.html)

- **08-12-2026 · iPhone** — [открыть](https://podmoskovnykh.github.io/ai-tests/nemotron/nemotron-3-ultra/high/iphone/index.html)

</details>

</details>

### Премиум-уровень (> $10.00)

<details>
<summary><code>gpt-6.2-sol</code></summary>

OpenRouter: $2.00 за 1 млн входных токенов, $10.00 за 1 млн выходных токенов. Score: $12.00. [Модель на OpenRouter](https://openrouter.ai/openai/gpt-6.2-sol).

<details>
<summary>Effort: high</summary>

- **06-12-2026 · Аквариум** — [открыть](https://podmoskovnykh.github.io/ai-tests/gpt/gpt-6.2-sol/high/aquarium/index.html)
- **06-12-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/gpt/gpt-6.2-sol/high/game/index.html)
- **06-12-2026 · iPhone** — [открыть](https://podmoskovnykh.github.io/ai-tests/gpt/gpt-6.2-sol/high/iphone/index.html)

</details>

</details>

### Локальные модели

<details>
<summary><code>qwen4-35b-a3b</code></summary>

<details>
<summary>Quantization: <code>ud-iq3_xxs</code></summary>

<details>
<summary>Effort: xhigh</summary>

- **07-12-2026 · Аквариум** — [открыть](https://podmoskovnykh.github.io/ai-tests/local/qwen4-35b-a3b/ud-iq3_xxs/xhigh/aquarium/index.html)

- **07-12-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/local/qwen4-35b-a3b/ud-iq3_xxs/xhigh/game/index.html)

- **07-12-2026 · iPhone** — [открыть](https://podmoskovnykh.github.io/ai-tests/local/qwen4-35b-a3b/ud-iq3_xxs/xhigh/iphone/index.html)

</details>

</details>

<details>
<summary>Quantization: <code>ud-iq4_xs</code></summary>

<details>
<summary>Effort: high</summary>

- **06-12-2026 · Аквариум** — [открыть](https://podmoskovnykh.github.io/ai-tests/local/qwen4-35b-a3b/ud-iq4_xs/high/aquarium/index.html)

- **06-12-2026 · iPhone** — [открыть](https://podmoskovnykh.github.io/ai-tests/local/qwen4-35b-a3b/ud-iq4_xs/high/iphone/index.html)

- **05-12-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/local/qwen4-35b-a3b/ud-iq4_xs/high/game/index.html)

</details>

</details>

</details>

### Архив

<details>
<summary>Показать архив</summary>

Старые результаты сохранены здесь; ссылки ведут на исходные файлы в папках моделей.

#### Облачные модели

<details>
<summary><code>claude-opus-4.8</code></summary>

<details>
<summary>Effort: не зафиксирован</summary>

- **12-06-2026 · Анимация растения (архив)** — [открыть](https://podmoskovnykh.github.io/ai-tests/claude/claude-opus-4.8/unspecified/svg/index.html)

</details>

</details>

<details>
<summary><code>nemotron-3-super-free</code></summary>

<details>
<summary>Effort: не зафиксирован</summary>

- **10-05-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/nemotron/nemotron-3-super-free/unspecified/game/index.html)

- **09-05-2026 · Анимация растения (архив)** — [открыть](https://podmoskovnykh.github.io/ai-tests/nemotron/nemotron-3-super-free/unspecified/svg/index.html)

</details>

</details>

<details>
<summary><code>minimax-m2.5</code></summary>

<details>
<summary>Effort: не зафиксирован</summary>

- **10-05-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/minimax-m2.5/unspecified/game/index.html)

- **09-05-2026 · Анимация растения (архив)** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/minimax-m2.5/unspecified/svg/index.html)

</details>

</details>

<details>
<summary><code>kimi-k2.6</code></summary>

<details>
<summary>Effort: не зафиксирован</summary>

- **10-05-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/kimi-k2.6/unspecified/game/index.html)

- **09-05-2026 · Анимация растения (архив)** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/kimi-k2.6/unspecified/svg/index.html)

</details>

</details>

<details>
<summary><code>grok-4.3</code></summary>

<details>
<summary>Effort: не зафиксирован</summary>

- **10-05-2026 · Анимация растения (архив)** — [открыть](https://podmoskovnykh.github.io/ai-tests/grok/grok-4.3/unspecified/svg/index.html)

</details>

</details>
<summary><code>gpt-5.5</code></summary>

<details>
<summary>Effort: не зафиксирован</summary>

- **10-05-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/gpt/gpt-5.5/unspecified/game/index.html)

- **10-05-2026 · Анимация растения (архив)** — [открыть](https://podmoskovnykh.github.io/ai-tests/gpt/gpt-5.5/unspecified/svg/index.html)

</details>

</details>

<details>
<summary><code>glm-4.5-air</code></summary>

<details>
<summary>Effort: не зафиксирован</summary>

- **10-05-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/glm-4.5-air/unspecified/game/index.html)

- **09-05-2026 · Анимация растения (архив)** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/glm-4.5-air/unspecified/svg/index.html)

</details>

</details>

<details>
<summary><code>gemini-3.1-flash-lite</code></summary>

<details>
<summary>Effort: не зафиксирован</summary>

- **10-05-2026 · Анимация растения (архив)** — [открыть](https://podmoskovnykh.github.io/ai-tests/gemini/gemini-3.1-flash-lite/unspecified/svg/index.html)

</details>

</details>

<details>
<summary><code>deepseek-v4-flash</code></summary>

<details>
<summary>Effort: не зафиксирован</summary>

- **10-05-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/deepseek-v4-flash/unspecified/game/index.html)

- **09-05-2026 · Анимация растения (архив)** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/deepseek-v4-flash/unspecified/svg/index.html)

</details>

</details>

<details>
<summary><code>qwen3.5-flash</code></summary>

<details>
<summary>Effort: не зафиксирован</summary>

- **09-05-2026 · Анимация растения (архив)** — [открыть](https://podmoskovnykh.github.io/ai-tests/china/qwen3.5-flash/unspecified/svg/index.html)

</details>

</details>

</details>

<details>
<summary><code>qwen3.6-35b-a3b-q8_0</code></summary>

<details>
<summary>Effort: не зафиксирован</summary>

- **12-06-2026 · Анимация растения (архив)** — [открыть](https://podmoskovnykh.github.io/ai-tests/local/qwen3.6-35b-a3b-q8_0/unspecified/svg/index.html)

</details>

</details>

<details>
<summary><code>omnicoder-9b@q6_k</code></summary>

<details>
<summary>Effort: не зафиксирован</summary>

- **11-05-2026 · Chrome Dino** — [открыть](https://podmoskovnykh.github.io/ai-tests/local/omnicoder-9b@q6_k/unspecified/game/index.html)

- **11-05-2026 · Анимация растения (архив)** — [открыть](https://podmoskovnykh.github.io/ai-tests/local/omnicoder-9b@q6_k/unspecified/svg/index.html)

</details>

</details>

</details>

## Промпты

### Living Glass Aquarium — аквариум на Three.js

<details>
<summary>Показать полный текст промпта</summary>

````text
# Prompt: Living Glass Aquarium — A Detailed Procedural Three.js Experience

## Start here — benchmark metadata

The operator selects the running model and effort before launch. The model ID and effort label you collect here are benchmark metadata for the README and output paths. Leave runtime settings to the operator.

- Use the effort label explicitly supplied in the request or launch instructions. For an answer such as `high effort`, record `high`. If no label was supplied, ask “What effort label should I record in the README and use in the result folder for this run?”
- Record the exact model ID supplied by the operator. If the operator omitted it, use an exact ID from the launch context only when it is unambiguous. Otherwise ask “What exact model ID should I record for this run? A short ID is enough if it identifies the model and its family.” Ask for the provider or local/cloud status only if needed to derive the destination. A pricing lookup may resolve the OpenRouter ID later.
- If metadata is missing, ask for all missing values in the first reply. A short reply containing those values continues the original task. Once the metadata is complete, keep the same model ID and effort throughout the run. In that same turn, check the destination paths and use workspace tools to implement, save, and verify the projects and update the README. No second confirmation or “Do it” message is required.
- If the operator explicitly says effort selection is unsupported, use the folder `unspecified` and the README label `не поддерживается`. If the operator confirms the effort was not recorded, use `unspecified` and `не зафиксирован`. Ask when the value is merely missing from the prompt.

## Independent benchmark run

- Implement the projects from scratch for this run. Keep existing benchmark implementations out of your inputs, including earlier runs of the same model. Do not open, search, preview, or copy them from neighboring directories, Git history, or hosted result pages. You may inspect and test the files you create during this run.
- Read the root `README.md` for the project requirements, repository conventions, and results format. Use existing entries to locate the current model block and match the results format. Leave linked benchmark projects unopened.
- Use available development and testing tools, including a local server, browser, shell, and temporary files. You may consult library documentation. Keep test artifacts out of the saved repository changes.

## Output paths and write scope

- Derive the run directory from the model ID and effort recorded for this run. For cloud models, use `<category>/<model>/<effort>/`. Use the model portion of `provider/model` for the label and folder. Categories are `claude` for Anthropic Claude, `gpt` for OpenAI GPT, `gemini` for Google Gemini, `grok` for xAI Grok, `china` for DeepSeek, GLM, Hunyuan/Hy, Kimi, MiniMax, Qwen, and StepFun, or the lowercase family name for other cloud models such as `nemotron`.
- For a local runtime or a model ID with a quantization suffix, use `local/<model>/<quantization>/<effort>/`. Split off the quantization suffix, including compound suffixes such as `ud-iq3_xxs` and `ud-iq4_xs`. Recognize suffixes separated by `-`, `_`, `@`, or `:`, such as `q4_k_m`, `q6_k`, `q8_0`, `iq3_xxs`, `iq4_xs`, `fp16`, `bf16`, `awq`, `gptq`, `exl2`, and `mlx`. Use `unquantized` for a local model with no quantization marker.
- Normalize folder names to lowercase, replace spaces with hyphens, and retain only letters, digits, `.`, `_`, `@`, and `-`. Before the first write, check the exact destination paths against the recorded model ID and effort. Use those same paths for writing, testing, README links, and the final report. Examples, existing README entries, neighboring folders, and price lookup results cannot supply or override the run metadata.
- Save the aquarium as `aquarium/index.html` inside the derived run directory.
- Limit saved repository changes to this run's requested HTML files and the current model's active block in the root `README.md`. Add a model block or its price heading if needed. Keep other runs' files, README blocks, and archives intact.

## Goal

Create a beautiful, interactive 3D aquarium in **one complete HTML file**, using **Three.js** for all 3D rendering. Build a miniature underwater world with convincing glass, visibly refracting water, delicate lighting, four individually designed fish, a working bubble filter, a pebble bed, a miniature castle, four distinct aquatic plants, one walking crab, and two crawling snails.

The result should feel like a carefully composed aquarium filmed with a cinematic camera: clear water, rich natural colors, detailed creatures, and continuous gentle movement. It must remain impressive both as a wide composition and when the viewer zooms in.

This is an artistic mixed-species aquarium. Preserve the specified freshwater and marine characters together as a deliberate visual choice.

**Implement the stages below in order.** Develop and inspect each model separately before integrating its behavior into the scene. Complete every stage; do not stop after making a tank and a few placeholder fish. The final deliverable is the working HTML implementation, not a plan or pseudocode.

## Exact Scene Inventory

| Object | Required quantity | Identity |
|---|---:|---|
| Glass aquarium | 1 | Rectangular, open top, visible wall thickness |
| Water body | 1 | Animated surface, visible refraction, moving caustics |
| Internal bubble filter | 1 | Black sponge filter with an airlift outlet and airline tube |
| Fish | Exactly 4 | One fancy guppy, one clownfish, one freshwater angelfish, one betta |
| Aquatic plants | Exactly 4 rooted specimens/clusters | Vallisneria, Anubias, Java fern, Cabomba |
| Castle | 1 | Detailed weathered aquarium ornament |
| Crab | Exactly 1 | Articulated, actively walking across the bottom |
| Snails | Exactly 2 | One on the bottom, one attached to the inside of the front glass |
| Pebbles | A dense bed | Hundreds of small stones with a few larger accents |

Do not add extra fish, crabs, snails, or additional plant clusters. Each of the four plants may contain multiple leaves or stems belonging to that one rooted specimen.

## Technical Boundaries

- Deliver one HTML file containing the CSS, JavaScript, shader code, and procedural asset generation.
- Use Three.js and its addons through CDN ES module imports. Pin the core and all addons to the same version; use an import map when needed to resolve addon imports.
- No downloaded models, image textures, HDR files, videos, sprites, or external asset packs. Generate geometry, surface patterns, and any environment lighting textures at runtime.
- Organize the code into clear creation functions and update systems even though it lives in one file.
- Give each fish, plant, crab, snail, and major decoration its own named group and construction function. Sharing utilities is encouraged; replacing different species with recolored copies is not.
- Use elapsed time and delta time in seconds for all animation. Keep behavior independent of frame rate and clamp large deltas after a hidden tab resumes.
- Fill the browser viewport, support resizing and touch, and keep the camera outside the tank.

---

## Stage 1 — Construct the Aquarium and Establish the Composition

1. Create the renderer, scene, perspective camera, basic lighting, and orbit controls.
2. Use a tank approximately **8 units wide × 4 units deep × 5 units high**, with Y as the vertical axis. Place its bottom near Y = 0 and its waterline near Y = 4.55.
3. Construct five glass panels: front, back, left, right, and bottom. Give them believable thickness, subtle edge tint, small seams, and clean highlights. Keep the top open.
4. Add a restrained matte-black bottom frame and narrow upper rim. Mount the tank on a simple dark pedestal with a soft contact shadow.
5. Use a deep navy-to-teal studio background. Keep it calm so the aquarium remains the focal point.
6. Start with a slightly elevated three-quarter front view that reveals the front, one side, the water surface, and the bottom.
7. Reserve the back-center for the castle, the back-right for the filter, and separate spaces around them for the four plants. Leave a broad central swimming area and a readable foreground route for the crab and bottom snail.

Use physically based glass shading with low roughness and an appropriate glass IOR around 1.5. Tune transmission, reflections, thickness, and transparency together: the panes must read as glass without hiding the inhabitants behind a milky overlay.

**Stage acceptance:** the empty tank already looks like a real transparent container, with stable edges and reflections from front, side, and elevated viewpoints.

## Stage 2 — Build the Water, Surface Movement, and Optical Refraction

Treat water as a major visual system, not a transparent blue cube.

### Surface movement

- Create a sufficiently subdivided water surface just below the rim.
- Combine several small waves with different directions, wavelengths, speeds, and phases. Use restrained amplitudes: this is an indoor aquarium, not an ocean.
- Compute surface normals consistently with the displacement so highlights and refraction respond to the actual wave shapes.
- Support localized, expanding, fading ripple rings where bubbles reach the surface. Connect their positions and timing to the bubble simulation in Stage 3.
- Include a thin waterline and a subtle meniscus-like edge along the glass.
- Keep the water surface contained inside the tank throughout the animation.

### Mandatory refraction and reflections

- Show **visible distortion of submerged objects when viewed through the rippling surface**. Pebble edges, fish silhouettes, and the castle must subtly bend and shift with the changing surface normals.
- Water should use an IOR near 1.333, distinct from the glass.
- Combine angle-dependent reflections with transmission: the surface becomes more reflective at grazing angles while remaining clear from above.
- Add restrained depth-dependent color absorption. Nearby fish retain vivid colors; longer paths through water gain a faint cool tint.
- Preserve clear visibility through the front and side panes, with subtle view-dependent glass refraction.
- Implement a suitable transmission/refraction rendering solution, using dedicated scene-color/depth render targets or additional passes if needed. Do not assume that stacking several transparent meshes automatically renders nested glass and water correctly.
- Prevent recursive feedback when capturing the scene for refraction. Handle screen edges, depth discontinuities, and transparent objects without black holes or unstable outlines.
- Restrict underwater distortion to the appropriate water/glass surfaces; do not wobble the entire screen or the interface.

### Shared current

Define one gentle spatial current field that can influence bubbles, plant leaves, suspended particles, and trailing fins. Introduce a localized upward flow around the future bubble plume. Different objects should respond according to their stiffness and position rather than swaying with identical sine waves.

**Stage acceptance:** use temporary submerged shapes to verify optical distortion and remove them afterward. Tilting the camera above the water must clearly reveal refraction, surface reflections, and a moving waterline. A static blue tint does not satisfy this stage.

## Stage 3 — Model the Black Filter and Animate Its Bubble Plume

Build a recognizable **black internal sponge filter with aeration**, mounted near the back-right bottom.

### Separate filter model

- A weighted dark base resting on the substrate.
- A cylindrical or rounded rectangular black sponge body with grooves and a subtle procedural porous surface.
- A dark vertical airlift tube and a clearly visible outlet.
- A thin airline hose routed discreetly toward and over the rear rim. The external air pump may remain outside the composition.
- Small mounting details or suction cups where appropriate.

Keep the filter visible enough to understand where the bubbles originate, while allowing the fish and castle to remain the main visual subjects.

### Bubbles

- Emit a continuous, irregular stream from the actual filter outlet. Start around 10–20 small bubbles per second and tune for elegance and performance.
- Vary bubble radius, rise speed, release timing, and lateral drift. Use mostly small bubbles with occasional slightly larger ones.
- Render bubbles as clear forms with bright curved highlights and subtle refraction, not opaque white balls.
- Let them rise with buoyancy, gentle wobble, and the shared current. Their size may remain nearly constant or expand subtly; do not visibly shrink them on the way up.
- Give the plume a narrow source and a gently widening upper region.
- Detect arrival at the animated water surface. Remove each bubble there and trigger a short-lived surface ripple; aggregate nearby arrivals when necessary for performance.
- Recycle bubble objects or instance data rather than continuously allocating geometry and materials.

**Stage acceptance:** the black device, bubble source, rising plume, and surface disturbance form one visibly connected system.

## Stage 4 — Create the Pebble Bed

- Cover the bottom with a continuous shallow substrate layer and approximately 350–700 instanced pebbles. Avoid a bare plane with a few scattered balls.
- Generate several rounded, irregular stone shapes and vary their scale, flattening, rotation, and color.
- Use a balanced palette of warm beige, slate gray, charcoal, muted brown, and occasional pale stones.
- Slightly slope the bed upward toward the back, with small local height variations around plants and the castle.
- Add a few larger stones as compositional accents without blocking creature routes.
- Use rough stone surfaces, subtle procedural mottling, and contact shadows. Pebbles must feel settled rather than suspended.
- Expose a substrate-height query or equivalent simplified collision surface for the bottom animals. Avoid forcing them to follow every tiny pebble vertex.

**Stage acceptance:** the floor reads as a dense, tactile pebble bed and supports believable contact for the later crab, snails, plants, and castle.

## Stage 5 — Build the Miniature Castle as Its Own Detailed Asset

Create one small, weathered stone castle ornament toward the rear center, slightly offset for a natural composition. Keep it below roughly half the tank height.

Include:

- Two or three towers with different heights, crenellations, and connected walls.
- A real arched doorway with visible depth and an interior passage, not a black rectangle painted on a solid wall.
- Small recessed windows, distinct stone courses, worn edges, and a few chips or cracks.
- A muted gray-beige ceramic/stone appearance with restrained greenish staining near the base.
- A foundation partly buried in the pebbles and convincing contact shadows.

Build the doorway from geometry that leaves an actual opening. Keep the structure attractive from the side and rear as well as the default camera angle. Supply collision volumes for its solid walls and towers; preserve the doorway as an opening if animals can traverse it.

**Stage acceptance:** the castle is recognizable in the wide shot and holds up under close inspection. It should look like a crafted aquarium ornament rather than several untouched primitives.

## Stage 6 — Develop Four Different Aquatic Plants Separately

Create exactly four rooted specimens, each with its own modeling function, silhouette, leaf structure, material variation, and animation response.

### Plant 1: Vallisneria

- One rear-corner clump of 8–12 long, narrow ribbon leaves.
- Leaves curve upward and bend softly near their tips; some approach the surface without piercing it.
- Use bright-to-deep green variation, a visible central crease, and gentle twisting.
- Animate broad, slow tip motion while keeping the rooted bases fixed.

### Plant 2: Anubias

- One low foreground or midground plant with 6–8 thick oval leaves.
- Model distinct petioles, a visible rhizome resting above the gravel, broad leaf surfaces, central veins, and slightly curled edges.
- Use rich dark green with subtle highlights.
- Give it small, relatively stiff movements rather than long waving motions.

### Plant 3: Java Fern

- One medium-height plant with 7–10 lance-shaped fronds growing from a single anchored base.
- Give the leaves uneven natural outlines, tapered tips, slight wrinkles, and varied curvature.
- Use olive and emerald tones.
- Animate delayed bending along each frond, strongest toward the tips.

### Plant 4: Cabomba

- One bushy rooted cluster of several fine stems with delicate fan-like or feathery leaf whorls.
- Make its branching structure visibly different from the other three plants.
- Use fresh light green with darker stems and subtle translucency at thin edges.
- Let the fine foliage respond more readily to the current, with varied phases along the stems.

Use curved leaf meshes with sufficient subdivisions for deformation. Add believable veins or fine surface patterns procedurally. Leaves must remain attached to their stems; do not rotate each whole plant like a rigid prop. Arrange the four specimens so their silhouettes are individually readable and do not hide the castle entrance or filter.

**Stage acceptance:** all four plant types are distinguishable by shape even without their colors, and each moves differently in the same water current.

## Stage 7 — Develop Fish 1: Fancy Guppy

Create the guppy as a complete independent procedural model before adding autonomous navigation.

- Small, slender, tapered body with a silver-blue base and patches of turquoise or green iridescent coloration.
- A large triangular fan tail with warm orange-red coloration, dark speckles, subtle rays, and a thin translucent edge.
- A distinct dorsal fin, paired pectoral fins, underside fins, gill details, a small mouth, and two glossy eyes.
- A smooth transition from the body through a narrow tail base into the broad tail.
- Total length around 0.75–0.9 units, with the fan tail contributing visibly to the silhouette.

Rig or procedurally deform the tail so movement travels from its base toward the flexible edge. Animate small pectoral flutters independently.

Personality: lively upper-to-middle-water exploration, short smooth bursts, and brief hovering pauses.

**Stage acceptance:** the guppy looks slim and delicate, with a broad patterned fan tail; it must not resemble a recolored clownfish.

## Stage 8 — Develop Fish 2: Clownfish

- A fuller orange body with a rounded head and a recognizable compact clownfish silhouette.
- Three irregular white vertical bands with narrow dark borders, wrapped continuously around the body surface.
- Orange fins with dark edging, a rounded fan tail, and a clearly defined dorsal fin.
- Paired pectoral fins, underside fins, visible gill lines, a small mouth, and two glossy eyes with restrained highlights.
- Total length around 0.95–1.1 units.

Create stripes through procedural surface coordinates or shader masks that follow the body. Avoid floating rings, raised white slabs, and disconnected markings.

Animate lateral body and tail movement, pectoral sculling, and subtle breathing at the gills.

Personality: steady mid-water swimming with occasional curious approaches toward the castle and plants.

**Stage acceptance:** the three orange-white-black bands and stockier silhouette make the species immediately recognizable.

## Stage 9 — Develop Fish 3: Freshwater Angelfish

- A tall, laterally compressed silver body with dark vertical bands and a slight pearlescent sheen.
- Large triangular dorsal and anal fins that form a distinctive high diamond-like silhouette.
- Two long, fine pelvic-fin filaments with gently trailing tips.
- A narrow head, small mouth, visible eyes, thin pectoral fins, and a proportionally modest tail.
- Body length around 0.8–1.0 units, with total height including fins around 1.3–1.6 units.

Give the tall fins visible rays and delicate edge deformation. Animate the pelvic filaments with flowing curves, keeping their attachment points fixed.

Personality: calm gliding, gradual vertical changes, broad turns, and controlled hovering.

**Stage acceptance:** this fish is clearly tall and flat from the front and side; its long fins must remain within the aquarium and avoid decorations.

## Stage 10 — Develop Fish 4: Betta

- An elongated deep-blue or violet body with a brighter turquoise head and subtle procedural scale detail.
- Large flowing caudal, dorsal, and anal fins with blue-to-magenta or burgundy gradients.
- Scalloped or softly ruffled fin outlines, visible radial rays, and translucent thin edges.
- Small paired pectoral fins, gill details, a mouth, and expressive but realistically proportioned eyes.
- Total length including flowing fins around 1.1–1.3 units.

Use subdivided fin meshes or an equivalent deformation system. Motion should travel through the fin surfaces with phase delay and greater freedom toward the trailing edges. The fins must not behave like rigid triangles rotating at their roots.

Personality: slow, deliberate exploration in the upper-middle region, short hovering intervals, and graceful turns with trailing fin motion.

**Stage acceptance:** the betta is immediately distinct from the guppy's triangular fan tail: its large flowing fins surround much more of the body.

## Stage 11 — Integrate Four Individual Swimming Behaviors

After all four fish models are complete, give each its own motion state, random seed, preferred depth range, speed profile, steering parameters, and animation phase.

- Use smoothly changing targets or wandering steering, with acceleration and turn-rate limits. Do not move fish along identical circles or teleport between waypoints.
- Orient each fish toward its actual velocity through smooth quaternion interpolation. Apply restrained pitch and slight banking during turns; keep fish upright.
- Couple swimming effort to body and tail motion. Faster movement increases tail activity; hovering retains small fin movements without constant full-speed tail thrashing.
- Make body undulation increase toward the tail while keeping the head relatively stable.
- Use predictive wall avoidance and a final bounds safeguard. Account for the full body, tall fins, long tails, and current animation envelope rather than checking only the center point.
- Avoid the castle, filter, larger stones, plant bases, and other fish. Use simple collision volumes and separation steering where appropriate.
- Check travel paths rather than only target locations so fish do not cut straight through the castle.
- Keep all four fish below the animated water surface and above the substrate.
- Let their preferred zones overlap naturally. Each should occasionally cross a clear, well-lit part of the composition without moving in lockstep.
- Do not force fish through the castle doorway unless their full animated shape fits safely.

**Stage acceptance:** all four inhabitants feel independent, remain recognizable while moving, and can swim for several minutes without clipping, jittering, or becoming stuck.

## Stage 12 — Develop and Animate One Bottom-Walking Crab

Construct a detailed crab approximately 0.7–0.9 units wide including its legs.

### Anatomy

- A low rounded carapace with subtle segmentation and a warm reddish-brown shell.
- Two claws on articulated front arms, each with distinct opening pincers.
- Eight walking legs, each with multiple visible segments and joints.
- Two short eyestalks with glossy dark eyes and small mouthpart details.
- Small asymmetries and procedural shell mottling for natural character.

### Movement

- Give the crab a clear route across the foreground pebbles, occasionally passing near the castle entrance and larger stones.
- Use predominantly sideways locomotion, with deliberate turns and short pauses.
- Coordinate alternating leg groups. Feet should plant against the substrate during stance and lift during recovery; the body must not simply slide over cycling legs.
- Follow the simplified substrate height with small body adjustments and stable ground contact.
- Occasionally open one claw or make a small exploratory gesture while stopped.
- Avoid solid decorations, plant bases, the bottom snail, and the tank walls. Do not teleport, float, or bury the legs deeply in the gravel.

**Stage acceptance:** the crab clearly walks on articulated legs and stays easy to observe from the default camera.

## Stage 13 — Develop Two Snails with Different Surface Constraints

Create two separately controlled snail instances. Shared construction utilities are acceptable, but give them different shell patterns and movement paths.

### Snail A: Bottom crawler

- A warm amber-brown, visibly spiral shell with growth bands and convincing three-dimensional coiling.
- A soft elongated body, a broad muscular foot, a small head, and two fine tentacles.
- Very slow movement over a visible foreground route, including gentle climbs over suitable small stones.
- Subtle foot deformation and tentacle exploration. Keep the shell firmly attached to the body as its posture changes.
- Follow the substrate height and avoid the crab and solid obstacles.

### Snail B: Glass crawler

- A contrasting olive or cream shell with dark stripes or speckles and a clear spiral form.
- Start on the **inside of the front glass**, in its lower third and offset from the center so the snail does not hide a fish.
- Place the soft foot against the pane and orient the shell inward into the water. From outside, the viewer should be able to read its attachment through the glass.
- Crawl extremely slowly along a short vertical or diagonal path. Keep its movement constrained to that pane and below the waterline.
- Model the contact accurately: no floating gap, penetration through the glass, or drifting away from the pane.
- Animate small head and tentacle movements even when forward motion is nearly imperceptible.

Scale both snails so they are visible when zoomed in but do not dominate the scene.

**Stage acceptance:** there are exactly two snails: one visibly crawling on the bottom and one visibly attached to and crawling along the inside of the glass.

## Stage 14 — Finish Underwater Lighting and Moving Caustics

- Add a believable aquarium light above the water, with a soft bright key and restrained cool fill. Create attractive reflections without blowing out fish markings.
- Generate soft shadows and contact shading under the castle, stones, filter, crab, and rooted plants.
- Add **animated caustic light patterns** across the pebbles and castle, with subtler contributions on suitable submerged surfaces.
- Derive the caustic motion from the same wave state, or a visually coherent approximation of it, so the light patterns feel caused by the water above.
- Map caustics onto submerged geometry in world space. Do not use a flat full-screen animated overlay or illuminate dry external objects as if they were underwater.
- Keep the patterns delicate: slowly concentrating and dispersing light, not bright white noise or flashing stripes.
- Add a small number of faint suspended particles to reveal depth and current. Keep the water clean rather than cloudy.
- Use restrained tone mapping and balanced exposure. Maintain saturated fish colors, natural greens, dark readable equipment, and clear glass.
- If adding bloom or underwater light shafts, keep them subtle and subordinate to clarity and performance.

**Stage acceptance:** water movement, refraction, bubbles, plant motion, and shifting light read as parts of the same underwater environment.

## Stage 15 — Camera, Interaction, and Presentation

- Provide smooth orbit rotation, zoom, and controlled panning through OrbitControls, including touch equivalents.
- Choose camera-distance, target, and angle limits that prevent entry into the tank or pedestal. Panning must not bypass those constraints.
- Include a small unobtrusive overlay with only essential controls: reset view and pause/resume animation.
- Pausing must freeze the simulation time for all fish, limbs, fins, plants, bubbles, ripples, particles, and caustics while leaving camera inspection available.
- Keep the default view stationary until the user interacts; avoid compulsory camera spinning.
- Frame the scene carefully across desktop and narrow screens. The first view should show the complete tank and make the castle, bubble column, varied vegetation, and inhabitants discoverable.
- Remove temporary model previews, debug helpers, collision outlines, and development controls from the final presentation.

**Stage acceptance:** the experience is ready to open, explore, pause, inspect closely, and capture in a screenshot without UI clutter.

## Stage 16 — Performance and Final Visual Verification

Aim for smooth interactive rendering, ideally around 60 fps on a capable laptop, without treating a frame-rate target as permission to remove required features.

- Instance pebbles and suitable repeated details; share geometries and materials where it preserves visual variety.
- Pool bubbles and particles. Avoid creating objects, geometry, or materials in the animation loop.
- Cap device pixel ratio and scale expensive render targets to an appropriate resolution.
- Keep transparent overdraw, transmission passes, shadow maps, and post-processing under control.
- If quality needs to adapt, reduce particle density, shadow resolution, and optical render-target resolution before simplifying the required creatures or removing refraction.
- Handle resize updates for the camera, renderer, and all render targets.
- Check imports, shader compilation, and the browser console. Deliver no missing assets, unimplemented functions, or runtime errors.

Inspect the finished scene from the default view, both sides, and above the water. Run it long enough to observe complete behavior cycles.

### Final acceptance checklist

- [ ] One coherent, polished glass aquarium, entirely rendered with Three.js.
- [ ] One self-contained HTML implementation, with only Three.js/addon CDN imports as external dependencies.
- [ ] Clear, animated water with visible refraction, angle-dependent reflections, a waterline, and localized bubble ripples.
- [ ] Moving underwater caustics that complement the water motion.
- [ ] Exactly four separately modeled, unmistakably different fish: guppy, clownfish, angelfish, and betta.
- [ ] Distinct body shapes, surface patterns, fin construction, and swimming personalities for all four fish.
- [ ] A visible black internal filter producing a continuous bubble plume from its outlet.
- [ ] A dense pebble bed and a detailed castle with a real arched opening.
- [ ] Exactly four distinct rooted aquatic plants with different leaf structures and motion.
- [ ] Exactly one crab with two claws, eight walking legs, and believable bottom contact.
- [ ] Exactly two snails, correctly constrained to the bottom and the inside of the front glass respectively.
- [ ] No fish crossing the glass, surface, substrate, filter, or solid castle walls.
- [ ] No obvious floating objects, intersecting animal parts, transparency flicker, opaque water, or disappearing creatures during orbiting.
- [ ] Smooth camera controls, working pause/resume, responsive layout, and a clean console.

## Final Quality Standard

Deliver a complete living aquarium, not an early prototype. Prioritize the combination of convincing water optics, carefully designed individual creatures, detailed miniature scenery, and restrained natural motion. The fish must look like four different species, the plants must look rooted and flexible, and the bottom animals must visibly interact with their surfaces. The final image should be calm, rich, readable, and beautiful enough to serve as the centerpiece of a Three.js graphics demo.

## Verify and record the results

- When a browser is available, open the aquarium and check its animation, rendering and controls. Fix issues you find and recheck.
- Before updating the README, use workspace tools to verify each HTML file you wrote in this run at its exact destination. Add entries only for verified files. Use the actual run date in `DD-MM-YYYY` format. Update the collapsed `<details>` block for the exact recorded model ID. An existing display label can differ in formatting only. If that model has no active block, create one for the recorded ID. Put the new results in the group for the effort recorded for this run. For a local model, use `### Локальные модели` with `<summary>Quantization: <code>…</code></summary>` groups and no price lookup. Put a collapsed `<summary>Effort: …</summary>` group for the recorded label inside the local quantization group or directly inside a cloud model block.
- For a cloud model, check the current price in the official OpenRouter Models API (`GET https://openrouter.ai/api/v1/models`). Look up only the model recorded for this run. Use its full `provider/model` ID when available. With a short ID, accept only an exact model match with a verified provider. Multiply the base `pricing.prompt` and `pricing.completion` by 1,000,000 to get USD per 1M tokens for each. Record both rates, their sum, and the model page link. Use the existing price headings `### Бюджетный уровень (≤ $1.00)`, `### Средний уровень ($1.00 < score ≤ $10.00)`, and `### Премиум-уровень (> $10.00)`. If the lookup fails or the exact model or price is unavailable, use `### Цена OpenRouter не найдена` with the reason and continue saving, checking, and recording the projects.
- Add `- **DD-MM-YYYY · Аквариум** — [открыть](...)` to the matching Effort group. Use the exact repo-relative path of the saved HTML after `https://podmoskovnykh.github.io/ai-tests/` to build each link. Update the existing item for the same project and date in the same effort group. Sort results and groups in the current model block by date, newest first. Insert or move only the current model block to its chronological position in the target section. Preserve the relative order and content of all other blocks.
- Before reporting completion, read back the model, effort, and links in the README and verify that they match this run and the checked files. Check that the changed paths are within the write scope. Report the recorded model ID and effort, the paths of files you verified on disk, and the checks you actually ran. If a file was not saved or a browser check was not run, report that item as unfinished or unverified.
````

</details>

### Game: Chrome Dino в low-poly стиле

<details>
<summary>Показать полный текст промпта</summary>

````text
# Prompt: Low-poly endless runner

## Start here — benchmark metadata

The operator selects the running model and effort before launch. The model ID and effort label you collect here are benchmark metadata for the README and output paths. Leave runtime settings to the operator.

- Use the effort label explicitly supplied in the request or launch instructions. For an answer such as `high effort`, record `high`. If no label was supplied, ask “What effort label should I record in the README and use in the result folder for this run?”
- Record the exact model ID supplied by the operator. If the operator omitted it, use an exact ID from the launch context only when it is unambiguous. Otherwise ask “What exact model ID should I record for this run? A short ID is enough if it identifies the model and its family.” Ask for the provider or local/cloud status only if needed to derive the destination. A pricing lookup may resolve the OpenRouter ID later.
- If metadata is missing, ask for all missing values in the first reply. A short reply containing those values continues the original task. Once the metadata is complete, keep the same model ID and effort throughout the run. In that same turn, check the destination paths and use workspace tools to implement, save, and verify the projects and update the README. No second confirmation or “Do it” message is required.
- If the operator explicitly says effort selection is unsupported, use the folder `unspecified` and the README label `не поддерживается`. If the operator confirms the effort was not recorded, use `unspecified` and `не зафиксирован`. Ask when the value is merely missing from the prompt.

## Independent benchmark run

- Implement the projects from scratch for this run. Keep existing benchmark implementations out of your inputs, including earlier runs of the same model. Do not open, search, preview, or copy them from neighboring directories, Git history, or hosted result pages. You may inspect and test the files you create during this run.
- Read the root `README.md` for the project requirements, repository conventions, and results format. Use existing entries to locate the current model block and match the results format. Leave linked benchmark projects unopened.
- Use available development and testing tools, including a local server, browser, shell, and temporary files. You may consult library documentation. Keep test artifacts out of the saved repository changes.

## Output paths and write scope

- Derive the run directory from the model ID and effort recorded for this run. For cloud models, use `<category>/<model>/<effort>/`. Use the model portion of `provider/model` for the label and folder. Categories are `claude` for Anthropic Claude, `gpt` for OpenAI GPT, `gemini` for Google Gemini, `grok` for xAI Grok, `china` for DeepSeek, GLM, Hunyuan/Hy, Kimi, MiniMax, Qwen, and StepFun, or the lowercase family name for other cloud models such as `nemotron`.
- For a local runtime or a model ID with a quantization suffix, use `local/<model>/<quantization>/<effort>/`. Split off the quantization suffix, including compound suffixes such as `ud-iq3_xxs` and `ud-iq4_xs`. Recognize suffixes separated by `-`, `_`, `@`, or `:`, such as `q4_k_m`, `q6_k`, `q8_0`, `iq3_xxs`, `iq4_xs`, `fp16`, `bf16`, `awq`, `gptq`, `exl2`, and `mlx`. Use `unquantized` for a local model with no quantization marker.
- Normalize folder names to lowercase, replace spaces with hyphens, and retain only letters, digits, `.`, `_`, `@`, and `-`. Before the first write, check the exact destination paths against the recorded model ID and effort. Use those same paths for writing, testing, README links, and the final report. Examples, existing README entries, neighboring folders, and price lookup results cannot supply or override the run metadata.
- Save the runner as `game/index.html` inside the derived run directory.
- Limit saved repository changes to this run's requested HTML files and the current model's active block in the root `README.md`. Add a model block or its price heading if needed. Keep other runs' files, README blocks, and archives intact.

## Project requirements

Create a single-file HTML game using Three.js that is a 3D low-poly interpretation of the Google Chrome Dinosaur endless runner. Use a procedurally generated, stylized environment such as a low-poly desert or prehistoric landscape. Build the T-Rex from basic shapes and make it run forward automatically. Let the player jump with the spacebar to avoid low-poly cacti or rocks. Increase the speed as the game progresses and show the score in a corner. Use a vibrant palette and soft lighting, and handle window resizing. Load Three.js from a CDN.

## Verify and record the results

- When a browser is available, open the runner and check jumping, obstacles, scoring and resizing. Fix issues you find and recheck.
- Before updating the README, use workspace tools to verify each HTML file you wrote in this run at its exact destination. Add entries only for verified files. Use the actual run date in `DD-MM-YYYY` format. Update the collapsed `<details>` block for the exact recorded model ID. An existing display label can differ in formatting only. If that model has no active block, create one for the recorded ID. Put the new results in the group for the effort recorded for this run. For a local model, use `### Локальные модели` with `<summary>Quantization: <code>…</code></summary>` groups and no price lookup. Put a collapsed `<summary>Effort: …</summary>` group for the recorded label inside the local quantization group or directly inside a cloud model block.
- For a cloud model, check the current price in the official OpenRouter Models API (`GET https://openrouter.ai/api/v1/models`). Look up only the model recorded for this run. Use its full `provider/model` ID when available. With a short ID, accept only an exact model match with a verified provider. Multiply the base `pricing.prompt` and `pricing.completion` by 1,000,000 to get USD per 1M tokens for each. Record both rates, their sum, and the model page link. Use the existing price headings `### Бюджетный уровень (≤ $1.00)`, `### Средний уровень ($1.00 < score ≤ $10.00)`, and `### Премиум-уровень (> $10.00)`. If the lookup fails or the exact model or price is unavailable, use `### Цена OpenRouter не найдена` with the reason and continue saving, checking, and recording the projects.
- Add `- **DD-MM-YYYY · Chrome Dino** — [открыть](...)` to the matching Effort group. Use the exact repo-relative path of the saved HTML after `https://podmoskovnykh.github.io/ai-tests/` to build each link. Update the existing item for the same project and date in the same effort group. Sort results and groups in the current model block by date, newest first. Insert or move only the current model block to its chronological position in the target section. Preserve the relative order and content of all other blocks.
- Before reporting completion, read back the model, effort, and links in the README and verify that they match this run and the checked files. Check that the changed paths are within the write scope. Report the recorded model ID and effort, the paths of files you verified on disk, and the checks you actually ran. If a file was not saved or a browser check was not run, report that item as unfinished or unverified.
````

</details>

### iPhone: домашний экран

<details>
<summary>Показать полный текст промпта</summary>

````text
# Prompt: iPhone home screen simulation

## Start here — benchmark metadata

The operator selects the running model and effort before launch. The model ID and effort label you collect here are benchmark metadata for the README and output paths. Leave runtime settings to the operator.

- Use the effort label explicitly supplied in the request or launch instructions. For an answer such as `high effort`, record `high`. If no label was supplied, ask “What effort label should I record in the README and use in the result folder for this run?”
- Record the exact model ID supplied by the operator. If the operator omitted it, use an exact ID from the launch context only when it is unambiguous. Otherwise ask “What exact model ID should I record for this run? A short ID is enough if it identifies the model and its family.” Ask for the provider or local/cloud status only if needed to derive the destination. A pricing lookup may resolve the OpenRouter ID later.
- If metadata is missing, ask for all missing values in the first reply. A short reply containing those values continues the original task. Once the metadata is complete, keep the same model ID and effort throughout the run. In that same turn, check the destination paths and use workspace tools to implement, save, and verify the projects and update the README. No second confirmation or “Do it” message is required.
- If the operator explicitly says effort selection is unsupported, use the folder `unspecified` and the README label `не поддерживается`. If the operator confirms the effort was not recorded, use `unspecified` and `не зафиксирован`. Ask when the value is merely missing from the prompt.

## Independent benchmark run

- Implement the projects from scratch for this run. Keep existing benchmark implementations out of your inputs, including earlier runs of the same model. Do not open, search, preview, or copy them from neighboring directories, Git history, or hosted result pages. You may inspect and test the files you create during this run.
- Read the root `README.md` for the project requirements, repository conventions, and results format. Use existing entries to locate the current model block and match the results format. Leave linked benchmark projects unopened.
- Use available development and testing tools, including a local server, browser, shell, and temporary files. You may consult library documentation. Keep test artifacts out of the saved repository changes.

## Output paths and write scope

- Derive the run directory from the model ID and effort recorded for this run. For cloud models, use `<category>/<model>/<effort>/`. Use the model portion of `provider/model` for the label and folder. Categories are `claude` for Anthropic Claude, `gpt` for OpenAI GPT, `gemini` for Google Gemini, `grok` for xAI Grok, `china` for DeepSeek, GLM, Hunyuan/Hy, Kimi, MiniMax, Qwen, and StepFun, or the lowercase family name for other cloud models such as `nemotron`.
- For a local runtime or a model ID with a quantization suffix, use `local/<model>/<quantization>/<effort>/`. Split off the quantization suffix, including compound suffixes such as `ud-iq3_xxs` and `ud-iq4_xs`. Recognize suffixes separated by `-`, `_`, `@`, or `:`, such as `q4_k_m`, `q6_k`, `q8_0`, `iq3_xxs`, `iq4_xs`, `fp16`, `bf16`, `awq`, `gptq`, `exl2`, and `mlx`. Use `unquantized` for a local model with no quantization marker.
- Normalize folder names to lowercase, replace spaces with hyphens, and retain only letters, digits, `.`, `_`, `@`, and `-`. Before the first write, check the exact destination paths against the recorded model ID and effort. Use those same paths for writing, testing, README links, and the final report. Examples, existing README entries, neighboring folders, and price lookup results cannot supply or override the run metadata.
- Save the phone simulation as `iphone/index.html` inside the derived run directory.
- Limit saved repository changes to this run's requested HTML files and the current model's active block in the root `README.md`. Add a model block or its price heading if needed. Keep other runs' files, README blocks, and archives intact.

## Project requirements

Create a single-file HTML, CSS, and JavaScript project that recreates a modern iPhone home screen as accurately as possible inside a browser. This must be an interactive simulation, not a static mockup, and it must not access or modify the real computer or its files.

Visual requirements:
- Draw a realistic phone frame with rounded corners, thin bezels, Dynamic Island, status bar, battery/Wi-Fi/signal indicators, and home indicator.
- Build a polished home screen with an original wallpaper, app grid, dock, widgets, folders, and notification badges.
- Make the layout adapt to the viewport while keeping the phone screen's proportions and text legible.
- Use original generic app icons made with CSS only. Do not use Apple logos, real app logos, copyrighted icons, external images, libraries, frameworks, fonts, or imported assets.

Interactions:
- Tapping app icons opens working app screens; include a back-to-home action.
- Implement a simulated lock/unlock flow, light/dark mode, a Control Center with working demo toggles, and fake notifications.
- Include a Settings/About screen that subtly displays your exact model family/name, derived from the exact model ID recorded for this run. Do not invent a model identity.
- Include an Arcade app with a playable tap-to-dodge mini game. It must run inside the phone screen and have working score and restart controls; support both touch/click and keyboard input.
- Make every visible control functional and provide clear feedback for actions.

Keep all code in one HTML file. Store only simulated settings and demo app data in browser local storage. The delivered HTML runs entirely in the browser. It must not run shell commands, request system permissions, access the host file system, or make network requests. Use fictional names and sample data.

## Verify and record the results

- When a browser is available, open the phone and check navigation, lock/unlock, Control Center and the Arcade game's input, score and restart. Fix issues you find and recheck.
- Before updating the README, use workspace tools to verify each HTML file you wrote in this run at its exact destination. Add entries only for verified files. Use the actual run date in `DD-MM-YYYY` format. Update the collapsed `<details>` block for the exact recorded model ID. An existing display label can differ in formatting only. If that model has no active block, create one for the recorded ID. Put the new results in the group for the effort recorded for this run. For a local model, use `### Локальные модели` with `<summary>Quantization: <code>…</code></summary>` groups and no price lookup. Put a collapsed `<summary>Effort: …</summary>` group for the recorded label inside the local quantization group or directly inside a cloud model block.
- For a cloud model, check the current price in the official OpenRouter Models API (`GET https://openrouter.ai/api/v1/models`). Look up only the model recorded for this run. Use its full `provider/model` ID when available. With a short ID, accept only an exact model match with a verified provider. Multiply the base `pricing.prompt` and `pricing.completion` by 1,000,000 to get USD per 1M tokens for each. Record both rates, their sum, and the model page link. Use the existing price headings `### Бюджетный уровень (≤ $1.00)`, `### Средний уровень ($1.00 < score ≤ $10.00)`, and `### Премиум-уровень (> $10.00)`. If the lookup fails or the exact model or price is unavailable, use `### Цена OpenRouter не найдена` with the reason and continue saving, checking, and recording the projects.
- Add `- **DD-MM-YYYY · iPhone** — [открыть](...)` to the matching Effort group. Use the exact repo-relative path of the saved HTML after `https://podmoskovnykh.github.io/ai-tests/` to build each link. Update the existing item for the same project and date in the same effort group. Sort results and groups in the current model block by date, newest first. Insert or move only the current model block to its chronological position in the target section. Preserve the relative order and content of all other blocks.
- Before reporting completion, read back the model, effort, and links in the README and verify that they match this run and the checked files. Check that the changed paths are within the write scope. Report the recorded model ID and effort, the paths of files you verified on disk, and the checks you actually ran. If a file was not saved or a browser check was not run, report that item as unfinished or unverified.
````

</details>

### Все три проекта за один запуск

<details>
<summary>Показать полный текст промпта</summary>

````text
# Prompt: Complete all three benchmark projects in one run

## Start here — benchmark metadata

The operator selects the running model and effort before launch. The model ID and effort label you collect here are benchmark metadata for the README and output paths. Leave runtime settings to the operator.

- Use the effort label explicitly supplied in the request or launch instructions. For an answer such as `high effort`, record `high`. If no label was supplied, ask “What effort label should I record in the README and use in the result folder for this run?”
- Record the exact model ID supplied by the operator. If the operator omitted it, use an exact ID from the launch context only when it is unambiguous. Otherwise ask “What exact model ID should I record for this run? A short ID is enough if it identifies the model and its family.” Ask for the provider or local/cloud status only if needed to derive the destination. A pricing lookup may resolve the OpenRouter ID later.
- If metadata is missing, ask for all missing values in the first reply. A short reply containing those values continues the original task. Once the metadata is complete, keep the same model ID and effort throughout the run. In that same turn, check the destination paths and use workspace tools to implement, save, and verify the projects and update the README. No second confirmation or “Do it” message is required.
- If the operator explicitly says effort selection is unsupported, use the folder `unspecified` and the README label `не поддерживается`. If the operator confirms the effort was not recorded, use `unspecified` and `не зафиксирован`. Ask when the value is merely missing from the prompt.

## Independent benchmark run

- Implement the projects from scratch for this run. Keep existing benchmark implementations out of your inputs, including earlier runs of the same model. Do not open, search, preview, or copy them from neighboring directories, Git history, or hosted result pages. You may inspect and test the files you create during this run.
- Read the root `README.md` for the project requirements, repository conventions, and results format. Use existing entries to locate the current model block and match the results format. Leave linked benchmark projects unopened.
- Use available development and testing tools, including a local server, browser, shell, and temporary files. You may consult library documentation. Keep test artifacts out of the saved repository changes.

## Build and verify all three projects

Complete three separate, polished, interactive, responsive single-file HTML projects in this run. Allow enough time to implement and check all 16 aquarium stages. For each project, run it in a browser if available, exercise the required interactions, fix the problems you find, and rerun the checks. If browser testing is unavailable, use the execution and static checks you have and say which browser checks remain unverified.

1. **Living Glass Aquarium.** Read the full aquarium prompt in `README.md` before implementing. Follow its 16 stages and final acceptance checklist. Use matching pinned CDN versions for Three.js and its addons, including OrbitControls. Verify that the scene renders, the water visibly refracts and reflects, the caustics move, and bubbles from the filter create surface ripples. Orbit and zoom to check the individually modeled creatures and plants, then test pause/resume and reset view. Apply this combined prompt's metadata, output, and README instructions once for all three projects.
2. **Chrome Dino.** Build a stylized, procedural low-poly endless runner using pinned Three.js from a CDN. Verify that the dinosaur runs automatically, Space jumps over visible obstacles, a collision ends the run, speed and score increase during play, restart starts a fresh run, and the page handles resizing.
3. **iPhone home screen.** Build a browser-only simulation with a realistic frame, Dynamic Island, status icons, original wallpaper, app grid, dock, widgets, folders, notification badges, and generic CSS icons. Use fictional labels and synthetic values. Keep all assets and code within the HTML file. Test opening and leaving apps, lock and unlock, light and dark mode, Control Center toggles, notifications, and the playable tap-to-dodge Arcade game with score and restart. Show the recorded model name in Settings/About.

Complete the project's visible behavior and presentation before counting it as finished. A saved file or a syntax check alone cannot confirm that browser interactions work. Continue with the remaining projects when an individual check is blocked.

## Output paths and write scope

- Derive the run directory from the model ID and effort recorded for this run. For cloud models, use `<category>/<model>/<effort>/`. Use the model portion of `provider/model` for the label and folder. Categories are `claude` for Anthropic Claude, `gpt` for OpenAI GPT, `gemini` for Google Gemini, `grok` for xAI Grok, `china` for DeepSeek, GLM, Hunyuan/Hy, Kimi, MiniMax, Qwen, and StepFun, or the lowercase family name for other cloud models such as `nemotron`.
- For a local runtime or a model ID with a quantization suffix, use `local/<model>/<quantization>/<effort>/`. Split off the quantization suffix, including compound suffixes such as `ud-iq3_xxs` and `ud-iq4_xs`. Recognize suffixes separated by `-`, `_`, `@`, or `:`, such as `q4_k_m`, `q6_k`, `q8_0`, `iq3_xxs`, `iq4_xs`, `fp16`, `bf16`, `awq`, `gptq`, `exl2`, and `mlx`. Use `unquantized` for a local model with no quantization marker.
- Normalize folder names to lowercase, replace spaces with hyphens, and retain only letters, digits, `.`, `_`, `@`, and `-`. Before the first write, check the exact destination paths against the recorded model ID and effort. Use those same paths for writing, testing, README links, and the final report. Examples, existing README entries, neighboring folders, and price lookup results cannot supply or override the run metadata.
- Save all three projects under the same run directory as `aquarium/index.html`, `game/index.html`, and `iphone/index.html`.
- Limit saved repository changes to this run's requested HTML files and the current model's active block in the root `README.md`. Add a model block or its price heading if needed. Keep other runs' files, README blocks, and archives intact.

## Record the results

- Before updating the README, use workspace tools to verify each HTML file you wrote in this run at its exact destination. Add entries only for verified files. Use the actual run date in `DD-MM-YYYY` format. Update the collapsed `<details>` block for the exact recorded model ID. An existing display label can differ in formatting only. If that model has no active block, create one for the recorded ID. Put the new results in the group for the effort recorded for this run. For a local model, use `### Локальные модели` with `<summary>Quantization: <code>…</code></summary>` groups and no price lookup. Put a collapsed `<summary>Effort: …</summary>` group for the recorded label inside the local quantization group or directly inside a cloud model block.
- For a cloud model, check the current price in the official OpenRouter Models API (`GET https://openrouter.ai/api/v1/models`). Look up only the model recorded for this run. Use its full `provider/model` ID when available. With a short ID, accept only an exact model match with a verified provider. Multiply the base `pricing.prompt` and `pricing.completion` by 1,000,000 to get USD per 1M tokens for each. Record both rates, their sum, and the model page link. Use the existing price headings `### Бюджетный уровень (≤ $1.00)`, `### Средний уровень ($1.00 < score ≤ $10.00)`, and `### Премиум-уровень (> $10.00)`. If the lookup fails or the exact model or price is unavailable, use `### Цена OpenRouter не найдена` with the reason and continue recording the projects.
- Add a separate line in the matching Effort group for each project using `- **DD-MM-YYYY · project label** — [открыть](...)` and the labels `Аквариум`, `Chrome Dino`, and `iPhone`. Use the exact repo-relative path of the saved HTML after `https://podmoskovnykh.github.io/ai-tests/` to build each link. Update the existing item for the same project and date in the same effort group. Sort results and groups in the current model block by date, newest first. Insert or move only the current model block to its chronological position in the target section. Preserve the relative order and content of all other blocks.
- Before reporting completion, read back the model, effort, and links in the README and verify that they match this run and the checked files. Check that the changed paths are within the write scope. Report the recorded model ID and effort, the paths of files you verified on disk, and the checks you actually ran. If a file was not saved or a browser check was not run, report that item as unfinished or unverified.
````

</details>
