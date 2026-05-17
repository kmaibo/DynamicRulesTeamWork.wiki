# Rule Engine

## Назначение

Rule Engine отвечает за проверку условий рекомендаций пользователей.

---

## Модель правила

Каждое правило состоит из:

- productId
- productName
- productText
- список условий (QueryConditionEntity)

---

## Поддерживаемые условия

- USER_OF
- ACTIVE_USER_OF
- TRANSACTION_SUM_COMPARE
- TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW

---

## Логика выполнения

1. Загружается правило
2. Проверяются все условия
3. Если все true → правило применимо
4. Если хотя бы одно false → правило отклоняется

---

## Особенности

- поддержка negate условий
- работа с динамическими правилами
- интеграция с UserKnowledgeRepository