## Hi, I`m Dmitriy — Prompt Engineer & AI Developer 👋

Я занимаюсь разработкой AI-решений, автоматизацией бизнес-процессов и созданием интеллектуальных ассистентов.
Мой основной фокус — **Prompt Engineering, RAG-системы, AI-ассистенты и интеграция LLM в прикладные задачи**.

> 🚀 Создаю AI-системы, которые не просто генерируют текст, а помогают решать реальные задачи.

---

## 🧠 Чем я занимаюсь

- 🤖 Разработка AI-ассистентов и чат-ботов
- 🧩 Prompt Engineering и оптимизация промптов
- 📚 Разработка RAG-систем и баз знаний
- 🔎 Поиск и обработка информации с использованием Vector DB
- ⚡ Автоматизация бизнес-процессов с помощью AI
- 🔗 Интеграция LLM через API
- 📊 Тестирование и оценка качества RAG-систем
- 🛡️ Проектирование безопасных AI-систем и RBAC
- 🎙️ Работа с мультимодальными AI-системами: текст, голос, изображения и документы

---

## 🛠️ Tech Stack

### AI / LLM

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-Architecture-blue?style=flat-square)
![Prompt Engineering](https://img.shields.io/badge/Prompt-Engineering-purple?style=flat-square)

- OpenAI API
- GPT models
- Prompt Engineering
- LLM
- RAG
- Embeddings
- Vision
- Speech-to-Text / Text-to-Speech
- LLM evaluation

### Backend / Development

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

- Python
- FastAPI
- REST API
- Async programming
- Webhooks
- SQLite
- PostgreSQL

### RAG / Vector Databases

- ChromaDB
- Weaviate
- Pinecone
- LangChain
- Embeddings
- Semantic Search
- Chunking
- Retrieval
- Top-K optimization
- RAG evaluation

### Automation

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

- n8n
- API integrations
- Workflow automation
- Telegram Bots
- Data processing
- AI automation

### Tools

- Git
- GitHub
- VS Code
- Docker
- PyInstaller
- Postman
- Linux / Windows

---

# 🚀 Featured Projects

## 🤖 Assistant Flow — Multimodal AI Assistant

Персональный мультимодальный AI-ассистент в Telegram.

### Возможности:

- 💬 Текстовый диалог с LLM
- 🎙️ Обработка голосовых сообщений
- 🖼️ Анализ изображений
- 📄 Работа с документами
- 📚 RAG-база знаний
- 🎨 Генерация изображений
- 🧠 Контекст и режимы работы ассистента
- 🔎 Семантический поиск

**Stack:** Python · OpenAI API · LangChain · ChromaDB · Telegram Bot API · RAG

🔗 [View Repository](https://github.com/kotovdmiser1981/Assistant-Flow)

---

## 📚 RAG System

Экспериментальная RAG-система для поиска информации в базе знаний.

В проекте реализованы:

- загрузка и индексация документов;
- разбиение документов на chunks;
- создание embeddings;
- семантический поиск;
- работа с несколькими vector stores;
- настройка `TOP_K`;
- сравнение точных запросов и синонимичных формулировок;
- контроль дублей;
- оценка качества ответов.

### Evaluation

Для проверки качества RAG используются тестовые сценарии:

- точные факты;
- вопросы с перефразировкой;
- синонимы;
- вопросы без ответа в базе знаний.

Для оценки используются метрики:

- Faithfulness
- Answer Relevancy
- Context Precision

**Stack:** Python · LangChain · OpenAI · ChromaDB · Weaviate · Pinecone · RAGAS

---

## ⚙️ Competition Monitor

AI-система мониторинга конкурентов.

Проект объединяет автоматический сбор информации, обработку данных и AI-анализ.

### Возможности:

- 🌐 сбор информации с сайтов;
- 📸 создание скриншотов;
- 📄 обработка PDF;
- 🤖 AI-анализ полученных данных;
- 💾 хранение данных в SQLite;
- 🖥️ desktop-интерфейс.

**Stack:** Python · FastAPI · Selenium · OpenAI API · PyQt6 · SQLite · PyInstaller

---

## 👨‍💻 AI HR Assistant

AI-система автоматизации обработки резюме и входящих сообщений кандидатов.

Основная идея проекта — автоматизировать первичную обработку откликов:

```text
Email
  ↓
Получение сообщения
  ↓
Извлечение резюме
  ↓
AI-анализ
  ↓
Структурированные данные
  ↓
Сохранение в БД
  ↓
Ответ кандидату
