# Задание 6. Настройка Rate Limiting

Конфигурация для NGINX с ограничением "не более 10 запросов в минуту на один IP-адрес"

[nginx.conf](/Task6/nginx.conf)

```nginx
http {
    # 10 запросов в минуту на один IP
    limit_req_zone $binary_remote_addr zone=per_ip_limit:10m rate=10r/m;

    # Настройка upstream для балансировки нагрузки
    upstream backend_servers {
        server backend1.example.com;
        server backend2.example.com;
        server backend3.example.com;
    }

    server {
        listen 80;

        location / {
            # Применяем лимит
            limit_req zone=per_ip_limit;

            # Явно указываем код ошибки
            limit_req_status 429;

            proxy_pass http://backend_servers;
        }
    }
}
```