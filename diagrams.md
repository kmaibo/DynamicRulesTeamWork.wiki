**##Алгоритм выдачи рекомендаций**

 - Последовательность работы
 - Пользователь отправляет запрос
 - RecommendationController получает userId
 - DynamicRuleService загружает правила
 - DynamicRuleEvaluator проверяет каждое правило
 - UserKnowledgeRepository выполняет проверки
 - Подходящие правила возвращаются пользователю
 - ****Telegram Bot отправляет рекомендации