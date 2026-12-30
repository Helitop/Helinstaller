<div align="center">

<h1>Helinstaller 2.0</h1>
<p><strong>Минималистичный центр настройки Windows на Uno Platform + WinUI 3 в стиле Material Design 3.</strong></p>

<p>
  <a href="https://github.com/Helitop/Helinstaller/releases/latest">
    <img src="https://img.shields.io/github/v/release/Helitop/Helinstaller?style=for-the-badge&color=8B3DB8&label=RELEASE" alt="Release"/>
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(x64)-9B47CE?style=for-the-badge" alt="Platform"/>
  <img src="https://img.shields.io/badge/.NET-10-6750A4?style=for-the-badge" alt=".NET 10"/>
  <img src="https://img.shields.io/badge/UI-Uno%20%2B%20MD3-C084FC?style=for-the-badge" alt="Material Design 3"/>
</p>

<p>
  <a href="https://helitop.github.io/helinstaller-web/">Официальный сайт</a> ·
  <a href="https://github.com/Helitop/Helinstaller/releases/latest">Скачать 2.0.0</a> ·
  <a href="https://github.com/Helitop/Helinstaller/issues">Сообщить о баге</a>
</p>

</div>

---

## Установка

1. Откройте раздел **[Releases](https://github.com/Helitop/Helinstaller/releases/latest)**.
2. Скачайте **`Helinstaller-win-Setup.exe`**.
3. Запустите установщик — приложение поставится в профиль пользователя (`%LocalAppData%\Helinstaller`), создаст ярлыки и будет обновляться через **Velopack**.

> Для применения твиков, работы с `diskpart`, Ventoy и активации WinRAR программа запрашивает права администратора.

---

## Что внутри 2.0.0

### 🎨 Персонализация Windows (Material You)
* Готовые авторские пресеты (включая *Pitch Black*, *Монохром* и *Duo-tone*).
* Автоматическая генерация палитр прямо из текущих обоев рабочего стола.
* Конструктор «Свой цвет» (2D SV/Hue-пикер, 8-слотовая `AccentPalette` Windows, раздельный цвет кнопок, активных и неактивных окон).
* Двойное живое превью и **резервная копия с откатом** исходных цветов Windows.

### 💿 Анализатор дисков (Sunburst Chart)
* Интерактивная круговая карта занятости диска на **Win2D**.
* Плавный drill-down по клику, хлебные крошки, разбивка по категориям файлов.
* Список крупнейших файлов с быстрым открытием в Проводнике и безопасным удалением в Корзину.

### 📦 Каталог приложений и Office 2024
* Установка и пакетное обновление программ через **WinGet** и **Microsoft Store** (очередь задач + прогресс на иконке в панели задач).
* Автоматическое развёртывание **Office 2024 Pro Plus / Visio** напрямую с Retail CDN Microsoft с докачкой образа `.img`.
* Поиск по всей базе WinGet с проверкой установленных версий и обновлений.
* Поддержка прямых ссылок и GitHub Releases (включая автоматическую распаковку `.zip`).

### 🛠️ Твики и активация
* Переключатели Проводника и панели задач (классическое меню Win10, расширения, скрытые файлы, «Завершить задачу», панель слева, вкладки Edge в `Alt+Tab`).
* Удобство и безопасность (`LongPaths`, залипание клавиш, акселерация мыши, UAC, брандмауэр, перезапуск Проводника).
* **Anti-Yandex** — удаление Яндекс.Музыки, смена региона рекомендаций и сброс промо-политик браузеров.
* Активация **WinRAR** и справочник по открытому методу **MAS (Massgrave)** для Windows и Office (без скрытого запуска скриптов).

### 🔌 Telegram MTProto-прокси
* Автоматический сбор свежих списков и реальная проверка **Fake-TLS / MTProto** handshake с измерением пинга.
* Потоковое появление рабочих серверов прямо во время проверки, фильтр быстрых (`< 250 мс`), поиск по IP/порту и копирование всех рабочих ссылок одной кнопкой.

### 💽 Загрузочная флешка Ventoy + OOBE
* Установка и обновление **Ventoy** прямо из приложения (автоматическое скачивание актуального релиза).
* Поддержка образов `.iso` и `.img`, форматирование в **exFAT** (поддержка Win 11 > 4 ГБ), автоперехват скачанных образов из «Загрузок».
* Встроенный офлайн-генератор **`autounattend.xml`** (`UnattendGenerator`): обход TPM/CPU/RAM и BypassNRO, локальный или Microsoft аккаунт, твики интерфейса, деблоатер и опциональная **автоустановка Helinstaller (Velopack)** при первом входе в Windows.

### ✨ Оболочка и производительность
* Новый **Hub & Spoke** интерфейс с круговым водяным преломлением (Win2D) и автоматической подстройкой эффектов под GPU / RDP (`Авто`, `Максимум`, `Лёгкий`, `Выключены`).
* Нативные уведомления Windows (в фоне), поддержка светлой/тёмной/системной темы и динамического акцента.

---

## Стек технологий

`C# / .NET 10` · `Uno Platform` · `WinUI 3` · `Material Design 3` · `Win2D` · `Velopack` · `WGet.NET` · `UnattendGenerator`

---

## Лицензия и дисклеймер

* Приложение взаимодействует с внешними открытыми инструментами и официальными источниками (**WinGet**, **Ventoy**, **Microsoft CDN**, **Massgrave**). Все торговые марки принадлежат их правообладателям.
* Исходный код ядра: _укажите здесь актуальную политику (Proprietary / MIT)_.
* Использование твиков, генератора `autounattend.xml` и сторонних скриптов осуществляется пользователем на свой страх и риск.

<p align="center">Сделано с ❤️ от <strong>Helitop</strong></p>
