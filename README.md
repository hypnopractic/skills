# Мои скиллы (Anton)

Кастомные agent-скиллы в формате [skills.sh](https://skills.sh) / Anthropic Agent Skills.
Каждый скилл — папка с `SKILL.md` (frontmatter: `name`, `description`).

## Скиллы

| Скилл | Назначение |
|---|---|
| `humanize-russian-text` | Убирает AI-маркеры из русского текста, делает голос живым. Триггеры: «перепиши живее», «слишком ИИ-шно», «убери канцелярщину». |
| `methodist-training` | Навык методиста: структура тренинга с нуля, научная база, тренды, адаптация под ЦА и хронометраж. |

## Установка

```bash
# глобально во все агенты на машине
npx skills add /Users/antonlvov/Claude/skills -g --all

# конкретный скилл в текущий проект
npx skills add /Users/antonlvov/Claude/skills -s humanize-russian-text
```

## Зачем репозиторий

Это стабильный источник правды для скиллов. Раньше `methodist-training`
существовал только во временной папке сессии desktop-приложения и мог
потеряться при пересоздании сессии — теперь он живёт здесь, под git.
