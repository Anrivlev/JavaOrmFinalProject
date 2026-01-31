
Итоговый проект | ORM-фреймворки для Java

Учебная платформа для онлайн-курса по ORM и Hibernate. Проект имитирует реальный заказ: образовательная компания нуждается в системе управления учебными курсами, которая позволит вести расписание занятий, раздавать задания студентам, собирать их решения и проводить тестирование знаний.

Функциональные возможности:
1. Хранение структуры курсов и учебных материалов
2. Управление студентами и преподавателями (пользователями)
3. Запись на курс
4. Выполнение домашних заданий
5. Прохождение тестов

Структура проекта
src/main/java/ru/educationplatform/
├── entity/          # JPA-сущности
├── repository/      # Репозитории
├── service/         # Сервисный слой
├── controller/      # REST-контроллеры
└── config/          # Конфиг приложения

src/test/java/ru/educationplatform/
└── EducationPlatformIntegrationTest.java

Используемые технологии
1. Java 17
2. Spring Boot 3.2.0
3. Spring Data JPA
4. Hibernate
5. СУБД PostgreSQL
6. Gradle

Выполненные технические требования:
1. 15 сущностей, отражающих предметную область учебной платформы, и включащих все виды связи.
2. По умолчанию используется ленивая загрузка.
3. Полная CRUD-функциональность.
4. Параметры подключения к PostgreSQL вынесены в application.properties
5. Функциональность покрыта интеграционными тестами.
6. REST API


Список сущностей и модель данных
1. User - пользователи системы
2. Profile - профиль пользователя
3. Category - категории курсов
4. Course - учебные курсы
5. Enrollment - записи студентов на курсы 
6. Module - модули курсов
7. Lesson - уроки в модулях
8. Assignment - задания
9. Submission - решения заданий
10. Quiz - тесты
11. Question - вопросы тестов
12. AnswerOption - варианты ответов
13. QuizSubmission - результаты тестов
14. CourseReview - отзывы о курсах
15. Tag - теги курсов

Установка и запуск
1. H2 (встроенная БД, без доп. установки):
```bash
./gradlew bootRun --args='--spring.profiles.active=h2'
```


2. PostgreSQL (рекомендуется для реального использования):

```bash
docker-compose up -d
docker-compose up postgres -d      # Только БД
```

```sql
CREATE DATABASE education_platform;
CREATE USER postgres WITH PASSWORD 'postgres';
GRANT ALL PRIVILEGES ON DATABASE education_platform TO postgres;
```

```bash
./gradlew bootRun
```


Сборка и тестирование
```bash
./gradlew build         # Сборка
./gradlew test          # Запуск тестов
./gradlew clean build   # Полная сборка с тестами
```

Приложение по умолчанию использует порт 8080: `http://localhost:8080`

H2 Console для проверки схемы
URL: `http://localhost:8080/h2-console`
JDBC: `jdbc:h2:mem:testdb`
Пользователь: `sa` (пароль не требуется)


REST API
1. Создать курс:
`POST /api/courses?title=Java Basics&description=Learn Java&categoryId=1&teacherId=1`
2. Получить курс:
`GET /api/courses/{id}`
`GET /api/courses/{id}/with-modules`
3. Список курсов:
`GET /api/courses`
`GET /api/courses/category/{categoryId}`
`GET /api/courses/teacher/{teacherId}`
4. Добавить модуль:
`POST /api/courses/{courseId}/modules?title=Module 1&orderIndex=1`


Запись на курсы
1. Записать студента:
`POST /api/enrollments?courseId=1&studentId=1`
2. Отписать от курса:
`DELETE /api/enrollments?courseId=1&studentId=1`
3. Список курсов студента:
`GET /api/enrollments/student/{studentId}/courses`


Работа с заданиями
1. Создать задание:
`POST /api/assignments?lessonId=1&title=Homework&description=Task description&dueDate=2024-12-31&maxScore=100`
2. Отправить решение:
`POST /api/assignments/{assignmentId}/submit?studentId=1&content=Solution text`
3. Оценить работу:
`PUT /api/assignments/submissions/{submissionId}/grade?score=95&feedback=Good work!`


Тестирование
1. Создать тест:
`POST /api/quizzes?moduleId=1&title=Quiz&timeLimit=30`
2. Добавить вопрос:
`POST /api/quizzes/{quizId}/questions?text=Question text&type=SINGLE_CHOICE`
3. Добавить вариант ответа:
`POST /api/quizzes/questions/{questionId}/options?text=Answer&isCorrect=true`
4. Пройти тест:
`POST /api/quizzes/{quizId}/take?studentId=1`


Демо-данные
Система автоматически заполняет базу примерами: преподаватель, два студента, категории, курсы, заполненные модули, задания, тесты, и отзывы.

Тестирование
Для запуска тестов:

```bash
./gradlew test
```
Интеграционные тесты используют Testcontainers и покрывают создание, ленивую загрузку, обработку ошибок и основные бизнес-сценарии.


Docker и CI/CD
В комплекте Dockerfile и docker-compose для быстрой миграции и запуска приложения.

```bash
docker-compose up -d
docker-compose down
```
GitHub Actions для автоматической сборки, тестирования и отчетности.



