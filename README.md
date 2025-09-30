## Метаданные студента
- Горкавчук Никита Михайлович
- Группа: **АС-64**
- № зачетной книжки: **220038**
- Email (учебный)
- GitHub Username: **Exage**
- Вариант **№6**
- Дата выполнения: **16 сентября 2025 года**
- ОС: **MacOS Sonoma 15.6.1, Docker Desktop/Engine: 27.x (Darwin)**
- ОС: **Alpine Linux v3.20, Docker Desktop/Engine: 27.x (Darwin)**

## Шаги для запуска

1. **Собрать Docker-образ Go-сервиса**:
```
docker build -t my-go-app:stu-220038-v6 .
```
2. **Поднять сервисы через docker-compose**:
```
docker compose up -d --build
```
3. **Проверить работу эндпоинтов**:
```
curl http://localhost:8092/health
```
4. **Проверить корректное завершение (graceful shutdown)**:
```
docker stop app-as-64-220038-v6
```