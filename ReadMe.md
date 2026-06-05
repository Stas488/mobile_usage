# Анализ поведения пользователей мобильного приложения

**Цель:** Классификация пользователей на 5 классов (от лёгкого до экстремального) на основе поведенческих метрик.

## Данные
- Источник: [Mobile Device Usage and User Behavior Dataset](https://www.kaggle.com/datasets/valakhorasani/mobile-device-usage-and-user-behavior-dataset)
- Признаки: время использования приложения, время экрана, расход батареи, трафик данных, возраст и др.

## Результаты
- Лучшая модель: Random Forest (accuracy 1.0, F1 1.0)
- Ключевые признаки: App Usage Time, Screen On Time, Data Usage
- Обнаружены нелинейные зависимости (ступенчатые пороги)

## Как запустить
1. Установить зависимости: `pip install -r requirements.txt`
2. Запустить ноутбуки в порядке нумерации.

## Использованные библиотеки
pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost
