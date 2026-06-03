# Ошибки GPT

## Кейс 1
Вход:
REC.Звонки // Сервис.Баги - Сокол. Смена модели для service_base на 5.1

Ожидали:
backend = SPTT (speech_to_text)
priority = P2

GPT выдал:
backend = notifications
priority = P3

Что исправить:
Добавить ключевые слова "звонок, подтверждение записи, распознавание речи" в service_dictionary.csv для SPTT.

## Кейс 2