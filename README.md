# Домашнее задание к занятию «GitLab»
Для выполнения задания 2 пришлось переподнять ВМ в облаке, поэтому IP адреса, а также названия папок и проектов будут отличаться.
## Задание 1
**Решение** </br>
Зарегистрированный раннер представлен на рисунке 1.1 </br>

<img src="img/Раннер.PNG" alt="Рисунок 1.1" width="auto" height="auto"></br>
Рисунок 1.1 Раннер.

Содержание конфига раннера представлено ниже:
```
root@ruscomp:/home/tankist# cat /etc/gitlab-runner/config.toml
concurrent = 1
check_interval = 0
connection_max_age = "15m0s"
shutdown_timeout = 0

[session_server]
  session_timeout = 1800

[[runners]]
  name = "runner-tankist"
  url = "http://192.168.10.36:8000"
  id = 1
  token = "glrtr-qYrKsrdoIzAMh6kBtdFkQ286MQpwOjEKdDozCw.01.120xzlmll"
  token_obtained_at = 2025-11-27T14:28:59Z
  token_expires_at = 0001-01-01T00:00:00Z
  executor = "shell"
  [runners.cache]
    MaxUploadedArchiveSize = 0
    [runners.cache.s3]
    [runners.cache.gcs]
    [runners.cache.azure]
```
## Задание 2
**Решение** </br>
 Успешно собранные сборки и файл .gitlab-ci.yml представлены на рисунке 2.1 </br>

 <img src="img/Задание 2.PNG" alt="Рисунок 2.1" width="auto" height="auto"></br>
 Рисунок 2.1 Успешно собранные сборки и файл .gitlab-ci.yml