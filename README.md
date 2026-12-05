# AI Model Benchmark Tests

Сравнительное тестирование моделей ИИ в задачах написания кода. Каждый тест — единственный запрос.

## Структура репозитория

Папка верхнего уровня соответствует модели, внутри неё находятся папки отдельных задач, а в каждой папке задачи хранится только итоговый `index.html`. Промпты находятся в конце этого файла. В таблицах ниже указаны только название модели и ссылка на результат.

## Модели и задачи

### svg

| Модель | Результат |
|---|---|
| `kimi-k2.6` | [открыть](https://podmoskovnykh.github.io/ai-tests/kimi-k2.6/svg/index.html) |
| `minimax-m2.5` | [открыть](https://podmoskovnykh.github.io/ai-tests/minimax-m2.5/svg/index.html) |
| `nemotron-3-super-free` | [открыть](https://podmoskovnykh.github.io/ai-tests/nemotron-3-super-free/svg/index.html) |
| `gpt-oss-120b` | [открыть](https://podmoskovnykh.github.io/ai-tests/gpt-oss-120b/svg/index.html) |
| `glm-4.5-air` | [открыть](https://podmoskovnykh.github.io/ai-tests/glm-4.5-air/svg/index.html) |
| `deepseek-v4-flash` | [открыть](https://podmoskovnykh.github.io/ai-tests/deepseek-v4-flash/svg/index.html) |
| `qwen3.5-flash` | [открыть](https://podmoskovnykh.github.io/ai-tests/qwen3.5-flash/svg/index.html) |
| `grok-4.3` | [открыть](https://podmoskovnykh.github.io/ai-tests/grok-4.3/svg/index.html) |
| `gemini-3.1-flash-lite` | [открыть](https://podmoskovnykh.github.io/ai-tests/gemini-3.1-flash-lite/svg/index.html) |
| `gpt-5.5` | [открыть](https://podmoskovnykh.github.io/ai-tests/gpt-5.5/svg/index.html) |
| `omnicoder-9b@q6_k` | [открыть](https://podmoskovnykh.github.io/ai-tests/omnicoder-9b@q6_k/svg/index.html) |
| `claude-opus-4.8` | [открыть](https://podmoskovnykh.github.io/ai-tests/claude-opus-4.8/svg/index.html) |
| `qwen3.6-35b-a3b-q8_0` | [открыть](https://podmoskovnykh.github.io/ai-tests/qwen3.6-35b-a3b-q8_0/svg/index.html) |

### game

| Модель | Результат |
|---|---|
| `kimi-k2.6` | [открыть](https://podmoskovnykh.github.io/ai-tests/kimi-k2.6/game/index.html) |
| `minimax-m2.5` | [открыть](https://podmoskovnykh.github.io/ai-tests/minimax-m2.5/game/index.html) |
| `nemotron-3-super-free` | [открыть](https://podmoskovnykh.github.io/ai-tests/nemotron-3-super-free/game/index.html) |
| `glm-4.5-air` | [открыть](https://podmoskovnykh.github.io/ai-tests/glm-4.5-air/game/index.html) |
| `deepseek-v4-flash` | [открыть](https://podmoskovnykh.github.io/ai-tests/deepseek-v4-flash/game/index.html) |
| `gpt-5.5` | [открыть](https://podmoskovnykh.github.io/ai-tests/gpt-5.5/game/index.html) |
| `omnicoder-9b@q6_k` | [открыть](https://podmoskovnykh.github.io/ai-tests/omnicoder-9b@q6_k/game/index.html) |
| `qwen4-35b-a3b-ud-iq4_xs` | [открыть](https://podmoskovnykh.github.io/ai-tests/qwen4-35b-a3b-ud-iq4_xs/game/index.html) |

## Промпты

Перед запуском замени `<model-slug>` в выбранном промпте на имя папки модели. После запуска добавь или обнови в таблице соответствующей задачи только название модели и ссылку на результат.

### SVG: растущее растение

```text
Build a single-file HTML/CSS/JS demo with no external libraries. Use inline SVG to simulate a plant growing: the stem extends, leaves sprout and unfurl with springy, wind-like motion, and the animation loops seamlessly forever.

Save the complete result as `<model-slug>/svg/index.html` in this repository. Replace `<model-slug>` with this model's folder name and create the task directory if needed. Keep all HTML, CSS, JavaScript, and SVG in that one file. Do not create separate prompt, report, asset, or build files.

Update the SVG table in the root `README.md` in the same change. Add one row containing only the model slug and this result link: `https://podmoskovnykh.github.io/ai-tests/<model-slug>/svg/index.html`. If a row for this model and task already exists, update it instead of adding a duplicate. Preserve all other rows.

When finished, report the paths to the result file and the updated README.
```

### Game: Chrome Dino в low-poly стиле

```text
Create a single-file HTML game using Three.js that is a 3D low-poly interpretation of the Google Chrome Dinosaur endless runner. Use a procedurally generated, stylized environment such as a low-poly desert or prehistoric landscape. Build the T-Rex from basic shapes and make it run forward automatically. Let the player jump with the spacebar to avoid low-poly cacti or rocks. Increase the speed as the game progresses and show the score in a corner. Use a vibrant palette and soft lighting, and handle window resizing. Load Three.js from a CDN.

Save the complete result as `<model-slug>/game/index.html` in this repository. Replace `<model-slug>` with this model's folder name and create the task directory if needed. Keep all game HTML, CSS, and JavaScript in that one file. Do not create separate prompt, report, asset, or build files.

Update the game table in the root `README.md` in the same change. Add one row containing only the model slug and this result link: `https://podmoskovnykh.github.io/ai-tests/<model-slug>/game/index.html`. If a row for this model and task already exists, update it instead of adding a duplicate. Preserve all other rows.

When finished, report the paths to the result file and the updated README.
```
