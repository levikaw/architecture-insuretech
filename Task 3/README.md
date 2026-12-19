# Задание 3. Переход на Event-Driven архитектуру


### Области
Сервис core-app осуществляет запрос к ins-product-aggregator раз в 15 минут
Сервис ins-comp-settlement осуществляет запрос к ins-product-aggregator раз в сутки
Сервис ins-comp-settlement осуществляет запрос к core-app раз в сутки

### Проблемы
- Сетевые задержки
- Возможные ошибки взаимодействия
- Неактуальность данных
- Низкая доступность при высоких нагрузках

### Предложение - переход на EDA

Репликация информации о страховых продуктах в сервис core-app и ins-comp-settlement на основе событий. При изменении/добавлении продукта сервис ins-product-aggregator генерирует событие, а сервисы core-app и ins-comp-settlement его обрабатывают.

При оформлении страховки сервис core-app генерирует событие, например, `InsuranceCreated`, а сервис ins-comp-settlement его обрабатывает.

### Схема решения

![schema](InsureTech_C4_сontainer-diagram.png)