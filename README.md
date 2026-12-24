# NovaSkill: свой отдел продаж

Интерактивный отчёт-лендинг: поток заявок, скорость ответа, воронка, расчёт штата и план перехода. Данные условные, собраны для тестового задания.

Сайт: https://perovanatali13-beep.github.io/novaskill-report/

Копия на Cloudflare: https://novaskill-report.calorie-counter-ai.workers.dev/

## Параметры адреса

| Параметр | Значения | По умолчанию |
|---|---|---|
| `month` | `jun`, `jul`, `aug` | `aug` |
| `funnel` | `warm`, `hot` | `hot` |
| `managers` | от 3 до 28 | `7` |
| `load` | `day`, `launch`, `peak` | `day` |
| `theme` | `dark`, `light` | `dark` |

Пример: `/?month=jul&funnel=warm&managers=9&load=peak#team`

## Публикация

Сборка не нужна, сайт лежит в `public/`.

```
git subtree push --prefix public origin gh-pages   # GitHub Pages
npx wrangler deploy -c wrangler.worker.toml          # Cloudflare
```
