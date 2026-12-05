# AI Model Benchmark Tests

Сравнительное тестирование моделей ИИ в задачах написания кода. Каждый тест — единственный запрос.

## Структура репозитория

Папка верхнего уровня соответствует модели, внутри неё задачи (`svg`, `game`), а в каждой папке задачи хранится только итоговый `index.html`. Промпты находятся в конце этого файла. Метаданные запусков и ссылки на результаты ведутся в таблицах ниже.

## Модели и задачи

### svg

| Модель | Провайдер | Агент | Время выполнения | Результат |
|---|---|---|---|---|
| `kimi-k2.6` | Nvidia | Kilo Code CLI | 4m 1s | [открыть](https://podmoskovnykh.github.io/ai-tests/kimi-k2.6/svg/index.html) |
| `minimax-m2.5` | OpenCode Zen | Kilo Code CLI | 36s | [открыть](https://podmoskovnykh.github.io/ai-tests/minimax-m2.5/svg/index.html) |
| `nemotron-3-super-free` | OpenCode Zen | Kilo Code CLI | 2m 22s | [открыть](https://podmoskovnykh.github.io/ai-tests/nemotron-3-super-free/svg/index.html) |
| `gpt-oss-120b` | Nvidia | Kilo Code CLI | 20s | [открыть](https://podmoskovnykh.github.io/ai-tests/gpt-oss-120b/svg/index.html) |
| `glm-4.5-air` | OpenRouter | Kilo Code CLI | 2m 35s | [открыть](https://podmoskovnykh.github.io/ai-tests/glm-4.5-air/svg/index.html) |
| `deepseek-v4-flash` | Polza.ai | Kilo Code CLI | 2m 11s | [открыть](https://podmoskovnykh.github.io/ai-tests/deepseek-v4-flash/svg/index.html) |
| `qwen3.5-flash` | Polza.ai | Kilo Code CLI | 26s | [открыть](https://podmoskovnykh.github.io/ai-tests/qwen3.5-flash/svg/index.html) |
| `grok-4.3` | Polza.ai | Kilo Code CLI | 31s | [открыть](https://podmoskovnykh.github.io/ai-tests/grok-4.3/svg/index.html) |
| `gemini-3.1-flash-lite` | Polza.ai | Kilo Code CLI | 19s | [открыть](https://podmoskovnykh.github.io/ai-tests/gemini-3.1-flash-lite/svg/index.html) |
| `gpt-5.5` | ChatGPT Plus | Codex | 1m 53s | [открыть](https://podmoskovnykh.github.io/ai-tests/gpt-5.5/svg/index.html) |
| `omnicoder-9b@q6_k` | Local | Kilo Code CLI | 1m 5s | [открыть](https://podmoskovnykh.github.io/ai-tests/omnicoder-9b@q6_k/svg/index.html) |
| `claude-opus-4.8` | Anthropic | Claude Code | 22m 32s | [открыть](https://podmoskovnykh.github.io/ai-tests/claude-opus-4.8/svg/index.html) |
| `qwen3.6-35b-a3b-q8_0` | — | — | — | [открыть](https://podmoskovnykh.github.io/ai-tests/qwen3.6-35b-a3b-q8_0/svg/index.html) |

### game

| Модель | Провайдер | Агент | Время выполнения | Результат |
|---|---|---|---|---|
| `kimi-k2.6` | Nvidia | Kilo Code CLI | 3m 59s | [открыть](https://podmoskovnykh.github.io/ai-tests/kimi-k2.6/game/index.html) |
| `minimax-m2.5` | OpenCode Zen | Kilo Code CLI | 1m 59s | [открыть](https://podmoskovnykh.github.io/ai-tests/minimax-m2.5/game/index.html) |
| `nemotron-3-super-free` | OpenCode Zen | Kilo Code CLI | 2m 15s | [открыть](https://podmoskovnykh.github.io/ai-tests/nemotron-3-super-free/game/index.html) |
| `glm-4.5-air` | OpenRouter | Kilo Code CLI | 2m 39s | [открыть](https://podmoskovnykh.github.io/ai-tests/glm-4.5-air/game/index.html) |
| `deepseek-v4-flash` | Polza.ai | Kilo Code CLI | 1m 22s | [открыть](https://podmoskovnykh.github.io/ai-tests/deepseek-v4-flash/game/index.html) |
| `gpt-5.5` | ChatGPT Plus | Codex | 8m 50s | [открыть](https://podmoskovnykh.github.io/ai-tests/gpt-5.5/game/index.html) |
| `omnicoder-9b@q6_k` | Local | Kilo Code CLI | 1m 44s | [открыть](https://podmoskovnykh.github.io/ai-tests/omnicoder-9b@q6_k/game/index.html) |
| `qwen4-35b-a3b-ud-iq4_xs` | OpenCode Zen | OpenCode | — | [открыть · 2026-12-05](https://podmoskovnykh.github.io/ai-tests/qwen4-35b-a3b-ud-iq4_xs/game/index.html) |

## Промпты

Перед запуском замени `<model-slug>` в выбранном промпте на имя папки модели. Передай провайдера и агента, если эти данные доступны. После запуска добавь или обнови строку в таблице соответствующей задачи.

### SVG: растущее растение

```text
Build a single-file HTML/CSS/JS demo with no external libraries. Use inline SVG to simulate a plant growing: the stem extends, leaves sprout and unfurl with springy, wind-like motion, and the animation loops seamlessly forever.

Save the complete result as `<model-slug>/svg/index.html` in this repository. Replace `<model-slug>` with this model's folder name and create the task directory if needed. Keep all HTML, CSS, JavaScript, and SVG in that one file. Do not create separate prompt, report, asset, or build files.

Update the SVG table in the root `README.md` in the same change. Add one row with the model slug, provider, agent, actual elapsed time, and this result link: `https://podmoskovnykh.github.io/ai-tests/<model-slug>/svg/index.html`. If a row for this model and task already exists, update it instead of adding a duplicate. Preserve all other rows. Record only known or measured metadata; use `—` for any value that was not provided, and do not guess.

When finished, report the paths to the result file and the updated README.
```

### Game: Chrome Dino в low-poly стиле

```text
Create a single-file HTML game using Three.js that is a 3D low-poly interpretation of the Google Chrome Dinosaur endless runner. Use a procedurally generated, stylized environment such as a low-poly desert or prehistoric landscape. Build the T-Rex from basic shapes and make it run forward automatically. Let the player jump with the spacebar to avoid low-poly cacti or rocks. Increase the speed as the game progresses and show the score in a corner. Use a vibrant palette and soft lighting, and handle window resizing. Load Three.js from a CDN.

Save the complete result as `<model-slug>/game/index.html` in this repository. Replace `<model-slug>` with this model's folder name and create the task directory if needed. Keep all game HTML, CSS, and JavaScript in that one file. Do not create separate prompt, report, asset, or build files.

Update the game table in the root `README.md` in the same change. Add one row with the model slug, provider, agent, actual elapsed time, and this result link: `https://podmoskovnykh.github.io/ai-tests/<model-slug>/game/index.html`. If a row for this model and task already exists, update it instead of adding a duplicate. Preserve all other rows. Record only known or measured metadata; use `—` for any value that was not provided, and do not guess.

When finished, report the paths to the result file and the updated README.
```
