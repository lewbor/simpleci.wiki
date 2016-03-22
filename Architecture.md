# Архитектура системы

SimpleCI состоит из нескольких независимых частей:
- [frontend](https://github.com/simpleci/frontend) - Web-интерфейс приложения
- [dispatcher](https://github.com/simpleci/dispatcher) - Компонент, отвечающий за координацию между веб-интерфейсом и worker - создание задач, обработке билд-логов и т.д.
- [worker](https://github.com/simpleci/worker) - Запускает задачи