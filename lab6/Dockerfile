# Используем легкий веб-сервер nginx
FROM nginx:alpine

# Копируем файлы проекта
COPY . /usr/share/nginx/html/

# Открываем порт 80
EXPOSE 80

# Запускаем nginx
CMD ["nginx", "-g", "daemon off;"]