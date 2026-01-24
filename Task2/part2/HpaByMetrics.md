# Задание 2. Динамическая маршрутизация на основании показателей количества запросов в секунду

## Настройка кластера

```bash
# Добавить репозиторий Prometheus-Community
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Установить kube-prometheus-stack
helm install prometheus prometheus-community/kube-prometheus-stack --namespace monitoring --create-namespace

# Проверить
kubectl get pods -n monitoring

# Применить манифесты
kubectl apply -f ./Task2/part2/deployment.yaml
kubectl apply -f ./Task2/part2/service.yaml 

# Установить Prometheus Adapter
helm install prometheus-adapter prometheus-community/prometheus-adapter --namespace monitoring

helm upgrade prometheus-adapter prometheus-community/prometheus-adapter \
  -n monitoring \
  --set prometheus.url=http://prometheus-kube-prometheus-prometheus.monitoring.svc \
  --set prometheus.port=9090

# Применить configMap и prometheus-adapter
kubectl apply -f ./Task2/part2/podmonitor.yaml 
kubectl apply -f ./Task2/part2/prometheus-adapter-config.yaml

# Открыть Prometeus UI
kubectl port-forward svc/prometheus-kube-prometheus-prometheus  9090:9090 -n monitoring
```

Проверки:
```bash
# Должен вывести непустой resources[]
kubectl get --raw "/apis/custom.metrics.k8s.io/v1beta1"

# Должен вывести непустой resources[]
kubectl get --raw \
"/apis/custom.metrics.k8s.io/v1beta1/namespaces/default/pods/*/http_requests_per_second"
```

Применить HPA
```bash
kubectl apply -f ./Task2/part2/hpa.yaml
```

Наблюдение
```bash
kubectl get hpa -w
```

## Решение

![scaling log](/Task2/part2/t2-p2-screen1.png)

![scaling log](/Task2/part2/t2-p2-screen2.png)

![scaling log](/Task2/part2/t2-p2-screen3.png)






