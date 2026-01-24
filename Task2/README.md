# Динамическая маршрутизация на основании показателей утилизации памяти

## Подготовка рабочей станции

1. Запустить minikune
```
minikube start --addons=metrics-server 
```

2. Пробросить порт к приложению:
```
minikube service scaletestapp-svc --url 
```

3. Запустить locust:
```
locust -f ./Task2/locust.py
```

4. Указать проброшенный урл как host. Запустить locust-тест.

5. Открыть дашборд
```
minikube dashboard 
```

## Решение

![scaling log](/Task2/t2-screen1.png)

![scaling log](/Task2/t2-screen2.png)

![scaling log](/Task2/t2-screen3.png)




