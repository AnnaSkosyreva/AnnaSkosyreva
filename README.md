<!--
  Профильный README для GitHub.

  Как использовать:
  1. Создай на GitHub репозиторий с именем, совпадающим с ником (например, medunitsa).
  2. Загрузи этот файл как README.md в корень.
  3. Замени все плейсхолдеры: your_nick, you@example.com, +49..., YOUR_USERNAME
     (последний — только в закомментированном блоке статистики внизу).
  4. Публичный репозиторий обязателен, иначе README не покажется на профиле.
-->

<div align="center">

# Медуница

**Системный и бизнес-аналитик. Собираю сайты и мини-CRM на вайб-кодинге.**

<img src="https://readme-typing-svg.demolab.com?font=Manrope&weight=600&size=20&duration=3000&pause=800&color=C24D19&center=true&vCenter=true&width=720&lines=%D0%9E%D1%82+%D0%BB%D0%B5%D0%BD%D0%B4%D0%B8%D0%BD%D0%B3%D0%B0+%D0%B4%D0%BE+%D0%BC%D0%B8%D0%BD%D0%B8-CRM;%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7+%D0%BF%D1%80%D0%BE%D1%86%D0%B5%D1%81%D1%81%D0%B0+%E2%86%92+%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0+%E2%86%92+%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D1%8B%D0%B9+%D0%BF%D1%80%D0%BE%D0%B4%D1%83%D0%BA%D1%82;%D0%9F%D0%B8%D1%88%D1%83+%D0%BF%D1%80%D0%BE%D0%BC%D0%BF%D1%82%D1%8B%2C+%D0%BE%D1%82%D0%B2%D0%B5%D1%87%D0%B0%D1%8E+%D0%B7%D0%B0+%D0%BB%D0%BE%D0%B3%D0%B8%D0%BA%D1%83" alt="От лендинга до мини-CRM">

<a href="https://t.me/your_nick"><img src="https://img.shields.io/badge/Telegram-@your__nick-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram"></a>
<a href="mailto:you@example.com"><img src="https://img.shields.io/badge/Email-you@example.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://wa.me/49000000000"><img src="https://img.shields.io/badge/WhatsApp-%D0%BD%D0%B0%D0%BF%D0%B8%D1%81%D0%B0%D1%82%D1%8C-25D366?style=flat-square&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>
<img src="https://img.shields.io/badge/%D0%BE%D1%82%D0%BA%D1%80%D1%8B%D1%82%D0%B0_%D0%BA_%D0%B7%D0%B0%D0%B4%D0%B0%D1%87%D0%B0%D0%BC-%D0%B4%D0%B0-2E7D32?style=flat-square" alt="Открыта к задачам">

</div>

> Мой подход простой: сначала разобраться, как устроен бизнес, и только потом писать код.
> Сайт — это не картинка, а точка входа в процесс: заявка должна дойти до таблицы,
> а таблица — превратиться в понятный учёт.

---

## Что я делаю

Запускаю задачи целиком — от формулировки до работающего файла. Не «нарисовать страницу», а закрыть бизнес-потребность.

| Направление | Что решаю | Что получается на выходе |
| :--- | :--- | :--- |
| **Лендинги** | Услуга есть, а понятного сайта нет | Одностраничник с одной целью — заявка. Адаптив, SEO-мета, скорость без сборки |
| **Формы заявок** | Заявки теряются в переписках | Модальная форма → WhatsApp или Google Таблица → уведомление в Telegram |
| **Мини-CRM** | Клиенты живут в блокноте и голове | Google Таблица со статусами, Apps Script, автоматические напоминания |
| **Квизы и опросы** | Нужно вовлечение и сбор контактов | Викторина или опрос с результатом, сегментацией и сбором ответов |
| **Презентации** | Материал есть, структуры нет | Markdown-сценарий по слайдам плюс готовый `.pptx` с заметками докладчика |
| **Моделирование** | Процесс «все знают, но никто не описал» | BPMN 2.0 / UML: как есть, как должно быть, с ролями и узкими местами |

---

## От лендинга до CRM: один процесс, а не набор файлов

```mermaid
flowchart LR
    A["Задача бизнеса"] --> B["Разбор процесса<br/>и аудитории"]
    B --> C["Структура страницы<br/>и тексты"]
    C --> D["Лендинг<br/>HTML / CSS / JS"]
    D --> E["Форма заявки"]
    E --> F{"Куда идёт заявка?"}
    F -->|"быстро"| G["WhatsApp"]
    F -->|"учёт"| H["Google Таблица"]
    H --> I["Telegram-уведомление"]
    H --> J["Мини-CRM:<br/>статусы, фильтры, напоминания"]
    G --> K["Контакт с клиентом"]
    J --> K
```

Каждый шаг можно остановить — и он будет законченным результатом. Но вместе они дают систему:
сайт приводит человека, форма фиксирует обращение, таблица не даёт обращению потеряться.

---

## Проекты

| Проект | Что это | Стек и особенности |
| :--- | :--- | :--- |
| **[Handwerker-Service](https://github.com/YOUR_USERNAME/handwerker-service)** | Лендинг «муж на час» для Берлина, двуязычный RU / DE | Чистый HTML/CSS/JS, переключатель языка с автозапоминанием, модальная форма, Apps Script + Telegram, Impressum и DSGVO-согласие |
| **[Автосервис](https://github.com/YOUR_USERNAME/avtoservice)** | Одностраничник автосервиса с записью на ремонт | Встроенная Яндекс Форма в модальном окне, inline SVG-иконки, SEO и JSON-LD |
| **[Честная молочка](https://github.com/YOUR_USERNAME/milksite)** | Оптовые поставки молочной продукции | Винтажная типографика, оригинальные SVG-иллюстрации, iframe-форма, reveal-анимации |
| **[Сайт-визитка](https://github.com/YOUR_USERNAME/mysite)** | Упаковка услуг аналитика: сайты, опросы, викторины | Пять секций, ноль зависимостей, форма с честной заглушкой и точками расширения |
| **[Сет-дизайн](https://github.com/YOUR_USERNAME/setdesign)** | Лендинг декораций под съёмки | Акцент на сроках и мудбордах, визуал целиком на CSS и SVG |
| **[Квизы по советскому кино](https://github.com/YOUR_USERNAME/soviet-cinema-quiz)** | Презентации-викторины: титул + 50 вопросов | PowerShell-скрипты сборки `.pptx`, JSON с вопросами, сценарий и заметки докладчика |

---

## Стек

<div align="left">
<p><b>Сайты</b></p>
<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
<img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
<img src="https://img.shields.io/badge/%D0%B1%D0%B5%D0%B7_%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8-%D0%B4%D0%B0-6A737D?style=flat-square" alt="Без сборки">
<br><br>
<p><b>Данные и интеграции</b></p>
<img src="https://img.shields.io/badge/Google_Apps_Script-4285F4?style=flat-square&logo=google&logoColor=white" alt="Apps Script">
<img src="https://img.shields.io/badge/Google_%D0%A2%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D1%8B-34A853?style=flat-square&logo=googlesheets&logoColor=white" alt="Google Таблицы">
<img src="https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram Bot API">
<img src="https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white" alt="WhatsApp">
<img src="https://img.shields.io/badge/%D0%AF%D0%BD%D0%B4%D0%B5%D0%BA%D1%81_%D0%A4%D0%BE%D1%80%D0%BC%D1%8B-FC3F50?style=flat-square" alt="Яндекс Формы">
<br><br>
<p><b>Анализ и документация</b></p>
<img src="https://img.shields.io/badge/BPMN_2.0-C24D19?style=flat-square" alt="BPMN 2.0">
<img src="https://img.shields.io/badge/UML-C24D19?style=flat-square" alt="UML">
<img src="https://img.shields.io/badge/Mermaid-FF3670?style=flat-square&logo=mermaid&logoColor=white" alt="Mermaid">
<img src="https://img.shields.io/badge/Markdown-000000?style=flat-square&logo=markdown&logoColor=white" alt="Markdown">
<br><br>
<p><b>Автоматизация и материалы</b></p>
<img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" alt="PowerShell">
<img src="https://img.shields.io/badge/PowerPoint-D24726?style=flat-square&logo=microsoftpowerpoint&logoColor=white" alt="PowerPoint">
<img src="https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white" alt="Netlify">
</div>

---

## Как я работаю с вайб-кодингом

Я не притворяюсь, что вручную пишу каждую строку. Код ускоряют ИИ-агенты — а я отвечаю за то,
что без человека действительно ломается:

- **Формулирую задачу** так, чтобы её можно было проверить, а не «сделай красиво».
- **Проектирую структуру**: какие секции, какие поля, какая схема данных, где точки расширения.
- **Пишу тексты**, от которых зависит конверсия, — их агент не придумает за бизнес.
- **Проверяю результат**: открывается ли без сервера, не ломается ли мобильная версия, доходит ли заявка.
- **Разбираю риски**: персональные данные, согласие, DSGVO, Impressum, потеря заявок.

Вайб-кодинг — это скорость исполнения, а не отказ от ответственности за результат.

---

## Принципы

| Принцип | Что это значит на практике |
| :--- | :--- |
| **Сначала процесс, потом пиксели** | Прежде чем верстать, разбираю, кто клиент, какой у него путь и что считается успехом |
| **Никакой магии** | Чистый HTML/CSS/JS без сборки: открывается двойным кликом, живёт на любом хостинге |
| **Заявка не должна теряться** | У формы всегда есть понятный маршрут и понятная ошибка, если что-то не ушло |
| **Честные заглушки** | Лучше явный плейсхолдер, чем выдуманная цифра или фейковый отзыв |
| **Артефакт, а не переписка** | Результат — файл в проекте плюс инструкция, чтобы всё работало без меня |
| **Юридическая гигиена** | Сбор персональных данных = согласие, политика обработки, AVV с сервисами |

---

## Что получаешь на выходе

- [x] Рабочий сайт: `index.html`, `styles.css`, `main.js` — без `npm install` и сборки
- [x] Адаптив от 360 px, проверенные состояния кнопок и форм
- [x] Форму, которая реально отправляет заявку — в WhatsApp, таблицу или на почту
- [x] Google Таблицу как мини-CRM: статусы, даты, напоминания, дублирование в Telegram
- [x] `README.md` с пошаговой инструкцией: что заменить перед публикацией и как проверить
- [x] По запросу — BPMN/UML-схему процесса или сценарий презентации

---

## Как проходит работа

1. **Разбор.** 20–30 минут разговора: что за бизнес, кто клиент, что считается заявкой.
2. **Структура.** Список секций, тексты, поля формы, схема данных. Согласуем на бумаге, а не в коде.
3. **Сборка.** Лендинг + форма + приём заявок. Показываю рабочую версию, а не макет.
4. **Приёмка.** Проверяем на телефоне, отправляем тестовую заявку, смотрим, куда она пришла.
5. **Передача.** Инструкция, что и где менять. Дальше правишь сам или возвращаешься ко мне.

<details>
<summary><b>Кому это подходит</b></summary>

<br>

- Малому бизнесу и локальным услугам — когда нужен один понятный сайт под одну услугу.
- Экспертам, консультантам и авторам курсов — когда нужно упаковать себя и собирать заявки.
- HR и организаторам мероприятий — когда нужен опрос или викторина со сбором ответов.
- Командам, где учёт до сих пор в переписках, — когда пора перенести клиентов в таблицу со статусами.

</details>

<details>
<summary><b>Чего я не делаю</b></summary>

<br>

- Не собираю тяжёлые корпоративные системы на React и микросервисах — для задач, которые решает
  таблица и статический сайт, это лишняя сложность и стоимость поддержки.
- Не обещаю рост конверсии в процентах без данных и тестов.
- Не публикую сайты с чужими персональными данными и без согласия на обработку.

</details>

---

<div align="center">

### Есть задача? Напиши, что нужно получить в итоге

<a href="https://t.me/your_nick"><img src="https://img.shields.io/badge/%D0%9D%D0%B0%D0%BF%D0%B8%D1%81%D0%B0%D1%82%D1%8C_%D0%B2_Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Написать в Telegram"></a>
<a href="mailto:you@example.com"><img src="https://img.shields.io/badge/%D0%9D%D0%B0%D0%BF%D0%B8%D1%81%D0%B0%D1%82%D1%8C_%D0%BD%D0%B0_%D0%BF%D0%BE%D1%87%D1%82%D1%83-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Написать на почту"></a>

<br><br>

<sub>Разбираюсь в процессе. Собираю быстро. Отвечаю за то, что работает.</sub>

</div>

<!--
  Статистика GitHub — раскомментируй и замени YOUR_USERNAME, когда репозиторий будет публичным.

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=YOUR_USERNAME&show_icons=true&hide_title=true&theme=default&border_radius=10" alt="GitHub stats" height="150">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_USERNAME&layout=compact&theme=default&border_radius=10" alt="Top languages" height="150">
</div>
-->
