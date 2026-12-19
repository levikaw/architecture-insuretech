# Задание 2. Динамическое масштабирование контейнеров

Deployment и Service доступны [тут](./deployment.yaml). Лимит памяти установлен на 10

Конфигурация HorizontalPodAutoscaler доступна [тут](./hpa.yaml)

Спецификация для Metric Server с флагом `--kubelet-insecure-tls` доступна [тут](./metric-server.yaml)

## До нагрузки

![before](Screen_Shot_2025-12-21_at_11.17.21_AM.png)

## После нагрузки

100 пользователей, rampup 5

![after](Screen_Shot_2025-12-21_at_11.21.50_AM.png)

Описание из `kubectl describe hpa` доступно [тут](./logs.txt)