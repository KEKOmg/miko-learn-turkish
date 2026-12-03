<p align="center">
  <img src="media/miko-cover.png" width="100%" alt="Miko Learn Turkish — iOS-приложение для изучения турецкого от A1 до A2">
</p>

<p align="center">Короткие интерактивные уроки турецкого для русскоязычных пользователей.</p>
<p align="center"><strong>28 уроков</strong> &nbsp;·&nbsp; <strong>217 упражнений</strong> &nbsp;·&nbsp; <strong>9 типов заданий</strong></p>
<p align="center"><a href="../README.md">English version</a></p>

## Экраны приложения

<p align="center">
  <img src="media/miko-gallery.png" width="100%" alt="Три экрана Miko: дневная цель, карта курса A1 и A2 и упражнение с правильным ответом">
</p>

<p align="center">
  <a href="media/home.png">Главный экран</a> &nbsp;·&nbsp;
  <a href="media/course.png">Карта курса</a> &nbsp;·&nbsp;
  <a href="media/lesson.png">Первый урок</a><br>
  <sub>Полноразмерные снимки с симулятора iPhone 16 Pro</sub>
</p>

## Что внутри

- **Уроки и практика.** Перевод, сопоставление пар, составление предложений, аудирование и произношение. Проверка ответов различает турецкие буквы `i` и `ı`.
- **Гостевой режим.** Курс встроен в приложение. SwiftData хранит прогресс на устройстве, поэтому для начала учёбы аккаунт не нужен.
- **Облачный прогресс.** При подключении Supabase приложение разделяет гостевой и авторизованный профили. RLS ограничивает доступ к записям владельцем. Восстановление уроков не начисляет XP повторно.

## Стек и проверка

Swift 6, SwiftUI, SwiftData, Apple Speech, AVFoundation, Supabase Auth, PostgreSQL, Swift Testing и XCTest. Опубликованный бета-снимок прошёл **368 модульных тестов** и собрался в Debug и Release для симулятора iOS.

## Запуск

1. Открой [Miko.xcodeproj](../Miko.xcodeproj) в Xcode 16.4 или новее.
2. Выбери схему **Miko** и симулятор iPhone с iOS 18 или новее.
3. Нажми **Run** и пройди онбординг. Для гостевого режима настройки Supabase не нужны.

Для регистрации, синхронизации и недельных лиг настрой собственный проект по [инструкции Supabase](../SUPABASE_SETUP.md). Для запуска на физическом iPhone укажи свою команду в **Signing & Capabilities**.

Это бета-версия для портфолио. Звук и распознавание речи на физическом устройстве ещё требуют проверки.

Автор — [Uladzislau Pryma](https://github.com/KEKOmg).
