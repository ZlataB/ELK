# Домашнее задание к занятию "`ELK`" - `Брусенцева Злата`


### Задание 1 - Elasticsearch

Развёрнут узел Elasticsearch в Docker с изменением стандартного имени кластера (`cluster.name=zlata-devops-cluster`). Выполнена проверка состояния кластера через HTTP API (`curl -X GET 'localhost:9200/_cluster/health?pretty'`), подтверждающая статус `green` и заданное имя кластера.

![Elasticsearch](https://github.com/ZlataB/ELK/blob/main/photo_2026-12-18_15-50-23.jpg)


---

### Задание 2 - Kibana

**Развёрнут и запущен веб-интерфейс Kibana (`http://89.169.152.235:5601`), подключённый к узлу Elasticsearch. В инструменте разработчика **Dev Tools (`Console`)** выполнен запрос `GET /_cluster/health?pretty`, получен корректный ответ кластера `200 OK`.
**
![Kibana](https://github.com/ZlataB/ELK/blob/main/photo_2026-12-18_15-50-34.jpg)

---

### Задание 3 - Logstash

Установлен веб-сервер Nginx и запущен контейнер Logstash, настроенный на чтение файла `/var/log/nginx/access.log`, разбор записей через фильтр `grok` (`COMBINEDAPACHELOG`) и отправку данных в индекс `nginx-logstash-*`. В Kibana создан соответствующий Index Pattern, логи Nginx отображаются в разделе **Discover**.

![Logstash](https://github.com/ZlataB/ELK/blob/main/photo_2026-12-18_15-50-37.jpg)

### Задание 4 - Filebeat

Контейнер Logstash остановлен, доставка логов Nginx переключена на легковесный агент **Filebeat** (`filebeat.yml`), настроенный на чтение `/var/log/nginx/access.log` и отправку данных напрямую в Elasticsearch в индекс `nginx-filebeat-*`. В Kibana создан новый Index Pattern, в разделе **Discover** подтверждено поступление свежих логов Nginx через Filebeat.

![Filebeat](https://github.com/ZlataB/ELK/blob/main/photo_2026-12-18_15-50-40.jpg)
