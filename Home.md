# Telegram Recommendation & Banking System Wiki

##  Описание проекта

Backend-система, объединяющая:
- банковскую доменную модель (accounts, cards, transactions)
- Telegram-бот интеграцию
- rule engine для рекомендаций
- статистику применения правил

Система анализирует поведение пользователей и формирует персонализированные рекомендации.

---

##  Технологии

- Java 17
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- PostgreSQL
- Maven
- Telegram Bot API
- Lombok

---

##  Основные модули

###  Пользователи
- Users
- UserController
- UserService

### 🏦 Банковская система
- Account
- Card
- Transactions

###  Telegram Bot
- UsersTgBot
- BotState

###  Rule Engine
- RuleEntity
- DynamicRuleEvaluator
- QueryConditionEntity
- DynamicRuleService

###  Статистика
- RuleStat
- RuleStatsController

---

##  Участники

- Backend Developer / TeamLead: Кирилл Майбо
- Backend Developer: Ольга Прохорова
- Backend Developer: Вирсавия Дышекова

---

##  Навигация по Wiki

- Архитектура системы
- Rule Engine
- API Documentation
- Deployment Guide