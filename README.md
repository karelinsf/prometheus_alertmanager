# Домашнее задание к занятию «Prometheus. Часть 2»

### Задание 1
Создайте файл с правилом оповещения, как в лекции, и добавьте его в конфиг Prometheus.

### Решение 1
Погасите node exporter, стоящий на мониторинге, и прикрепите скриншот раздела оповещений Prometheus, где оповещение будет в статусе Pending

![Скриншот](https://github.com/karelinsf/prometheus_alertmanager/blob/main/screen/node-exporter-stop.png)

![Скриншот](https://github.com/karelinsf/prometheus_alertmanager/blob/main/screen/pending.png)

### Задание 2
Установите Alertmanager и интегрируйте его с Prometheus.

### Решение 2
Скриншот Alerts из Prometheus, где правило оповещения будет в статусе Fireing, и скриншот из Alertmanager, где будет видно действующее правило оповещения

![Скриншот](https://github.com/karelinsf/prometheus_alertmanager/blob/main/screen/alert_prometheus.png)

![Скриншот](https://github.com/karelinsf/prometheus_alertmanager/blob/main/screen/alertmanager.png)

### Задание 3
Активируйте экспортёр метрик в Docker и подключите его к Prometheus.

### Решение 3
Скриншот браузера с открытым эндпоинтом, а также скриншот списка таргетов из интерфейса Prometheus.*

![Скриншот](https://github.com/karelinsf/prometheus_alertmanager/blob/main/screen/docker-endpoint.png)

![Скриншот](https://github.com/karelinsf/prometheus_alertmanager/blob/main/screen/docker-target.png)

### Задание 4*
Создайте свой дашборд Grafana с различными метриками Docker и сервера, на котором он стоит.

![Скриншот](https://github.com/karelinsf/prometheus_alertmanager/blob/main/screen/grafana-dashboard.png)
