# SmartSupport 🤖
### Интеллектуальная система поддержки клиентов на базе RAG и LLM

<div align="center">

[![Hackathon Finalist](https://img.shields.io/badge/T1_Hackathon-4th_Place_Finalist-gold?style=for-the-badge&logo=target)](https://github.com/NiQkir1/SmartSupportHakaton)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docker.com)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

**Команда:** ЧСВ Team • **Мероприятие:** Всероссийский хакатон Т1 • **Результат:** 🏆 Финалист (4-е место)

</div>

---

## 📖 О проекте

**SmartSupport** — интеллектуальная AI-система помощи операторам первой и второй линий технической поддержки. Сервис автоматически анализирует входящий запрос клиента, нормализует сленг и профессиональные термины, извлекает релевантные инструкции из базы знаний с помощью гибридного RAG-поиска и генерирует готовый ответ оператору за секунды.

### ✨ Ключевые возможности

- 🎯 **Умная классификация:** определение категории и подкатегории вопроса с точностью **92–95%**.
- 🔍 **RAG-поиск по базе знаний:** семантический векторный поиск на эмбеддингах `bge-m3` с переранжированием.
- 🗣 **Нормализация языка:** автоматическое распознавание сленга, сокращений и англицизмов (*«я хочу море» → «карта MORE»*, *«каско» → «КАСКО»*).
- 🔄 **Петля обратной связи (Feedback Loop):** переранжирование ответов на основе оценок операторов (бонус +15% проверенным ответам).
- ⚡ **Сжатие и очистка запросов:** удаление вежливых стоп-слов и извлечение сути проблемы (сжатие объема текста до 70%).
- 🖥 **Эргономичный UI:** интерфейс оператора с поддержкой горячих клавиш (`Ctrl+Enter`, `Ctrl+V`, `Ctrl+C`).
- 🐳 **Docker-Ready:** развертывание одной командой через Docker Compose.

---

## 📊 Метрики и эффективность

| Метрика | Значение |
|---|---|
| **Top-3 точность поиска в БЗ** | **92–95%** |
| **Top-1 попадание в точный ответ** | **78–82%** |
| **Время ответа LLM-пайплайна** | **3–7 секунд** |
| **Ускорение обработки тикета оператором** | **до 20x** |
| **Сжатие длинных клиентских обращений** | **до 70%** |

---

## 🏗 Архитектура решения

```mermaid
flowchart TD
    Client["Клиентское обращение"] --> UI["Веб-интерфейс оператора (Flask)"]
    UI --> Cleaner["Нормализатор сленга & Очистка текста"]
    Cleaner --> Embedder["Эмбеддинги (bge-m3)"]
    Cleaner --> Classifier["Классификатор категорий"]
    Embedder --> VectorSearch["Векторный поиск по базе знаний (Cosine Sim)"]
    VectorSearch --> FeedbackRanker["Переранжирование (Feedback Loop)"]
    FeedbackRanker --> TopK["Топ-K релевантных статей"]
    TopK --> LLM["LLM Генератор ответа (Qwen 2.5 72B)"]
    LLM --> UI
    UI --> OperatorFeedback["Оценка оператора (👍 / 👎)"]
    OperatorFeedback -.-> FeedbackRanker
```

---

## 🛠 Технологический стек

- **Ядро:** Python 3.11, Flask
- **LLM & Embeddings:** Qwen2.5-72B-Instruct, BAAI/bge-m3 (мультиязычные эмбеддинги)
- **RAG & Search:** Vector similarity, семантическое ранжирование, кэширование
- **Инфраструктура:** Docker, Docker Compose, Gunicorn
- **Интерфейс:** HTML5, CSS3, JavaScript, Vanilla Web UI

---

## 🚀 Быстрый старт

### 1. Клонирование репозитория
```bash
git clone https://github.com/NiQkir1/SmartSupportHakaton.git
cd SmartSupportHakaton/hakaton/support_system
```

### 2. Конфигурация окружения
Создайте файл `.env` в директории `hakaton/support_system`:
```bash
SCIBOX_API_KEY=your_api_key_here
```

### 3. Запуск через Docker Compose
```bash
docker-compose up -d --build
```
Сервис станет доступен по адресу: `http://localhost:5000`

### 4. Локальный запуск (Windows без Docker)
```cmd
run.bat
```

---

## 📁 Структура проекта

```
SmartSupportHakaton/
├── README.md                           # Главная документация проекта
├── .gitignore                          # Правила исключений Git
└── hakaton/
    └── support_system/
        ├── app.py                      # Flask веб-сервер и маршрутизация API
        ├── classifier.py               # Модуль классификации запросов
        ├── knowledge_search.py         # Векторный RAG-поиск по базе знаний
        ├── response_generator.py       # Промптинг и обращение к LLM
        ├── anglicism_normalizer.py     # Нормализатор сленга и терминов
        ├── text_extractor.py           # Очистка и суммаризация длинных текстов
        ├── feedback_system.py          # Модуль обратной связи операторов
        ├── config.py                   # Настройки и переменные среды
        ├── data/                       # База знаний и словари сленга
        ├── static/                     # CSS, JS, ассеты интерфейса
        ├── templates/                  # Шаблоны страниц оператора
        ├── Dockerfile                  # Сборка контейнера
        └── docker-compose.yml          # Оркестрация сервиса
```

---

## 👥 Авторы

- **Кирилл Чечулин ([@NiQkir1](https://github.com/NiQkir1))** — Архитектура RAG-пайплайна, бэкенд, LLM-интеграция.
- **ЧСВ Team** — Командная разработка в рамках хакатона Т1.
