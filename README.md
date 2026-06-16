---
# Практическое задание 32

## ЭФМО-02-25 

## Алиев Каяхан Командар оглы
---
# Тема работы
Публикация приложения в Kubernetes (минимальный манифест)

## Цели занятия
Научиться публиковать сервис в Kubernetes: описывать Deployment и Service, передавать конфигурацию через ConfigMap, добавлять readiness/liveness проверки.

## Коды статуса:
-	200 OK — успешный ответ
-	201 Created — ресурс создан
-	204 No Content — успешно, без тела
-	400 Bad Request — неверные данные
-	404 Not Found — ресурс не найден
-	422 Unprocessable Entity — некорректные данные по смыслу
-	500 Internal Server Error — внутренняя ошибка

# Примечания по конфигурации и требования

Для запуска требуется:

Go: версия 1.25.1

<img width="841" height="232" alt="Установка Git и Go" src="https://github.com/user-attachments/assets/8e01d831-5a7f-4376-8348-9052b240aec9" />


# Команды запуска/сборки
## 1) Клонировать данный репозиторий в удобную для вас папку:
```Powershell
git clone https://github.com/kayahan81/pz32
```
## 2) Перейти в папку pz19:
```Powershell
cd pz32
```
## 3) Загрузка зависимостей:
```Powershell
go mod tidy
```
## 4) Команда запуска
В первом окне
```Powershell
go run
```

# Проверка работоспособности
## Проверить ConfigMap
```Powershell
kubectl get configmap
```

## Проверить Secret
```Powershell
kubectl get secret
```

## Проверить Pods
```Powershell
kubectl get pods
```

## Проверить Service
```Powershell
kubectl get svc
```

## Проверить Deployment
```Powershell
kubectl get deployment
```
