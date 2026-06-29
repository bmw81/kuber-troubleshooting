# Домашнее задание к занятию "`Хранение в K8s`" - `Белов Михаил`

### Цель задания

Устранить неисправности при деплое приложения.

### Чеклист готовности к домашнему заданию

1. Кластер K8s.

### Задание. При деплое приложение web-consumer не может подключиться к auth-db. Необходимо это исправить

1. Установить приложение по команде:
```shell
kubectl apply -f https://raw.githubusercontent.com/netology-code/kuber-homeworks/main/3.5/files/task.yaml
```
2. Выявить проблему и описать.
3. Исправить проблему, описать, что сделано.
- Создать namespaces web и data:
```
alias k=kubectl
k create namespace web
k create namespace data
```
- Образ radial/busyboxplus:curl не поддерживается. Изменил на alpine/curl:latest
- Изменить имя сервиса с `auth-db` на полное доменное имя: `auth-db.data.svc.cluster.local`
- Проверить логи pod web:
```
k logs web-consumer-dc86d8c47-k9wdv -n web
```
4. Продемонстрировать, что проблема решена.

![curl auth-db](./img/curl_auth-db.png)