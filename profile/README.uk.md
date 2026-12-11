<p align="center">
  <img src="./assets/keylesspay.svg" width="276" alt="KeylessPay">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%9F%D1%83%D0%B1%D0%BB%D1%96%D1%87%D0%BD%D0%B8%D0%B9%20%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA-%D0%9F%D0%BE%D1%87%D0%B0%D1%82%D0%BE%D0%BA%202027-6741BD?style=flat&amp;labelColor=32264C" alt="Публічний запуск · Початок 2027" />
  <a href="https://keylesspay.io/uk/"><img src="https://img.shields.io/badge/%D0%A1%D0%B0%D0%B9%D1%82-31465F?style=flat&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iMi4yIiBzdHJva2UtbGluZWNhcD0icm91bmQiPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTIiIHI9IjkiLz48ZWxsaXBzZSBjeD0iMTIiIGN5PSIxMiIgcng9IjQiIHJ5PSI5Ii8%2BPHBhdGggZD0iTTMgMTJoMTgiLz48L3N2Zz4%3D" alt="Сайт KeylessPay" /></a>
  <a href="https://x.com/KeylessPay"><img src="https://img.shields.io/badge/%40KeylessPay-20252D?style=flat&amp;logo=x&amp;logoColor=white" alt="KeylessPay on X" /></a>
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.ru.md">Русский</a> · <strong>Українська</strong>
</p>

<h1 align="center">Криптоплатежі безпосередньо на ваш гаманець</h1>

KeylessPay надає бізнесу сторінку для приймання криптоплатежів. Покупці платять безпосередньо на гаманець магазину. KeylessPay відстежує транзакції в блокчейні та повідомляє магазин про зміни статусу платежу.

## Три способи приймати оплату

- **Платіжне посилання вручну.** Виставте рахунок і надішліть покупцеві посилання для разової оплати.
- **Сторінка оплати KeylessPay через API.** Створюйте рахунки на своєму сервері й перенаправляйте покупців на готову сторінку оплати.
- **Оплата на власному сайті.** Показуйте реквізити у своєму інтерфейсі. Покупець залишається на вашому сайті, а ваш сервер керує рахунком і перевіряє його статус через API KeylessPay.

**Що знадобиться.** Налаштуйте гаманець KeylessPay. Якщо інтегруєтеся через API, ваш сервер створює рахунки та перевіряє, чи оплачені вони.

## Куди надходять кошти

### Що таке гаманець магазину?

![Розширення Chrome](https://img.shields.io/badge/%D0%A0%D0%BE%D0%B7%D1%88%D0%B8%D1%80%D0%B5%D0%BD%D0%BD%D1%8F%20Chrome-31465F?style=flat&logo=googlechrome&logoColor=white) ![Мобільні застосунки](https://img.shields.io/badge/%D0%9C%D0%BE%D0%B1%D1%96%D0%BB%D1%8C%D0%BD%D1%96%20%D0%B7%D0%B0%D1%81%D1%82%D0%BE%D1%81%D1%83%D0%BD%D0%BA%D0%B8-31465F?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iMi4yIiBzdHJva2UtbGluZWNhcD0icm91bmQiPjxyZWN0IHg9IjYuNSIgeT0iMi41IiB3aWR0aD0iMTEiIGhlaWdodD0iMTkiIHJ4PSIyIi8%2BPHBhdGggZD0iTTExIDE4aDIiLz48L3N2Zz4%3D)

Ви створюєте гаманець KeylessPay на своєму пристрої та зберігаєте приватні ключі й фразу відновлення. Кожен рахунок отримує окрему адресу з цього гаманця. За адресою KeylessPay пов’язує переказ із рахунком.

<h3 align="center">Як проходить платіж</h3>

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/payment-flow-uk-compact.svg">
    <img src="./assets/payment-flow-uk.svg" alt="Магазин створює рахунок через KeylessPay. Покупець платить на адресу з гаманця магазину. KeylessPay відстежує оплату в блокчейні. Сервер магазину запитує статус через API або отримує підписаний вебхук.">
  </picture>
</p>

## Як підключити магазин

**Документація з інтеграції буде доступна разом із публічним запуском.**

1. **Створіть рахунок на сервері.** Збережіть ідентифікатор рахунку разом із замовленням. Перенаправте покупця за готовим посиланням або покажіть реквізити у своєму інтерфейсі.
2. **Виберіть, як отримувати статус платежу.** Кожен варіант працює самостійно:
   - **Підписані вебхуки.** KeylessPay надсилає оновлення на ваш сервер. Перевірте підпис, зіставте подію з рахунком, обробляйте кожен ID події лише раз та ігноруйте застарілі оновлення.
   - **Запит статусу через API.** Ваш сервер запитує в KeylessPay поточний статус рахунку. API можна використовувати й разом із вебхуками, щоб уточнити статус у будь-який момент.

> [!IMPORTANT]
> **Виконуйте замовлення лише після того, як ваш сервер підтвердив, що рахунок оплачено повністю або з переплатою.** Повернення покупця зі сторінки оплати, виявлення переказу чи недоплата самі по собі не підтверджують готовності замовлення до виконання.

**Перший тестовий платіж.** Створіть і оплатіть рахунок у тестовому середовищі, а потім перевірте кінцевий статус вибраним способом. Якщо використовуєте вебхуки, налаштуйте тестовий обробник так, щоб він обробив одну подію й відповів помилкою. Коли KeylessPay повторить доставку, перевірте, що замовлення виконано лише один раз.

---

Ми будуємо інфраструктуру для автоматизації криптоплатежів.
