# Архитектура системы

## 📌 Общая схема

Client → Gateway → Services

---

## 🧩 Описание сервисов

### user-service
- управление пользователями
- интеграция с Keycloak (OAuth2 / JWT)
- хранение базовой информации о пользователях

---

### video-service
- управление видео
- хранение метаданных
- работа с MinIO (S3 API)
- генерация presigned URL

---

### interaction-service
- лайки
- комментарии

---

### gateway-service
- маршрутизация запросов
- проверка JWT