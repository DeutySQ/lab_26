# ЛР 26 — Языковые модели: API и диалог

**Дисциплина:** ДУП.03 «Введение в технологии искусственного интеллекта»
**Группа:** ИИ-13
**Студент:** <Фамилия Имя>
**Преподаватель:** Дрыгваль Валерия Станиславовна

## Цель работы

Понять HTTP/JSON, хранение истории сообщений, обработку ошибок и
параметры генерации. Научиться разделять режим имитации (mock) и
реальный запрос к локальной LLM (Ollama).

## Команды запуска

```bash
python -m venv .venv
# Windows PowerShell:
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe main.py
# Linux / macOS:
./.venv/bin/python -m pip install -r requirements.txt
./.venv/bin/python main.py