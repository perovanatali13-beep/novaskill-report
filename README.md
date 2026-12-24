# NovaSkill: свой отдел продаж

Интерактивный отчёт-лендинг: поток заявок, скорость ответа, воронка, расчёт штата и план перехода. Данные условные, собраны для тестового задания.

Сайт: https://novaskill-report-d5k.pages.dev/

## Параметры адреса

| Параметр | Значения | По умолчанию |
|---|---|---|
| `month` | `jun`, `jul`, `aug` | `aug` |
| `funnel` | `warm`, `hot` | `hot` |
| `managers` | от 3 до 28 | `7` |
| `load` | `day`, `launch`, `peak` | `day` |

Пример: `/?month=jul&funnel=warm&managers=9&load=peak#team`

## Публикация

Сборка не нужна, сайт лежит в `public/`.

```
npx wrangler pages deploy
```
