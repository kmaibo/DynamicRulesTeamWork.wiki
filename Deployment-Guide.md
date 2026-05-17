## Системные требования

- Java 17+
- Maven 3.8+
- PostgreSQL 13+

Для работы проекта обязательно создать базы данных
Проект работает с 3-мя базами данных
1 бд хранит информацию о пользователях приложения и их аккаунтах
2 бд хранит информация правила рекомендаций 
3 бд хранит информацию о пользователях телеграмм бота

spring.datasource.primary.url=jdbc:postgresql://localhost:5432/ваша бд 
spring.datasource.primary.username=postgres
spring.datasource.primary.password=postgres
spring.datasource.primary.driver-class-name=org.postgresql.Driver

spring.datasource.secondary.url=jdbc:postgresql://localhost:5432/ваша бд 
spring.datasource.secondary.username=postgres
spring.datasource.secondary.password=postgres
spring.datasource.secondary.driver-class-name=org.postgresql.Driver

spring.datasource.telegram.url=jdbc:postgresql://localhost:5432/ваша бд 
spring.datasource.telegram.username=postgres
spring.datasource.telegram.password=postgres
spring.datasource.telegram.driver-class-name=org.postgresql.Driver

spring.jpa.hibernate.ddl-auto=update

./mvnw clean package
