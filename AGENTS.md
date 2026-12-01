# Phomemo M250 Sticker Studio (`olha`) — инструкция для любого AI

Веб-приложение (React + Vite + TypeScript + Tailwind) для дизайна и печати наклеек на принтере Phomemo M250 с локальным HTTPS-мостом через Cloudflare Tunnel (`cloudflared.exe`).

## Ключевые параметры

- **Рекомендация модели первым делом:** какую бы модель ни выбрал владелец (FIX), сразу после его вопроса первой строкой оцени задание и порекомендуй лучшую модель из его списка (`💡 Рекомендуемая модель: <модель> — <почему>. Можешь переключить или продолжить на текущей.`). Тексты и мелкие правки — `Gemini 4 Hydrogen` / `Gemini 3.8 Flash` / `Gemini Flash-Lite Latest` / `DeepSeek V4.1 Flash 1017` / `GLM-5.3-Flash`; скриншоты и фото — `Gemini 4 Argon` / `Gemini 4 Hydrogen` / `Gemini 3.8 Flash` / `GLM-5.3-Flash` / `Nemotron 3.5 Super VL (free)`; ежедневный кодинг — `Gemini 4 Argon` / `Gemini 4 Neon`; сложный код, backend и архитектура — `Gemini 4 Carbon` / `Gemini 4 Neon` / `Qwen 3.8 Max` / `Kimi K3.1 Pro` / `DeepSeek V4 Pro` / `GLM-5.3`. Владелец сам решает — переключить модель или продолжить.
- **Папка:** `C:\Projects\olha`
- **GitHub:** `https://github.com/dvrart/phomemo-m250-stickers` (ветка `master`, публикация `bridge.json` в ветку `gh-pages`)
- **Локальные файлы вне Git:** `cloudflared.exe`, `.m250_print_job.bin`, `dist/`, `node_modules/`.
- **Важно по путям Windows:** в `vite.config.ts` используются ASCII-пути внутри `C:/Projects/olha` во избежание проблем с кириллицей в имени пользователя Windows.

## Основные команды

- Локальный запуск (с туннелем и публикацией URL моста в `gh-pages/bridge.json` через `gh api`): `npm run dev`
- Сборка: `npm run build`
- Предпросмотр сборки: `npm run preview`
