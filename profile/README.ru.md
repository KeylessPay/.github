<p align="center">
  <img src="./assets/keylesspay.svg" width="276" alt="KeylessPay">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%9F%D1%83%D0%B1%D0%BB%D0%B8%D1%87%D0%BD%D1%8B%D0%B9%20%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA-%D0%9D%D0%B0%D1%87%D0%B0%D0%BB%D0%BE%202027-6741BD?style=flat&amp;labelColor=32264C" alt="Публичный запуск · Начало 2027" />
  <a href="https://keylesspay.io/"><img src="https://img.shields.io/badge/%D0%A1%D0%B0%D0%B9%D1%82-31465F?style=flat&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iMi4yIiBzdHJva2UtbGluZWNhcD0icm91bmQiPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTIiIHI9IjkiLz48ZWxsaXBzZSBjeD0iMTIiIGN5PSIxMiIgcng9IjQiIHJ5PSI5Ii8%2BPHBhdGggZD0iTTMgMTJoMTgiLz48L3N2Zz4%3D" alt="Сайт KeylessPay" /></a>
  <a href="https://x.com/KeylessPay"><img src="https://img.shields.io/badge/%40KeylessPay-20252D?style=flat&amp;logo=x&amp;logoColor=white" alt="KeylessPay on X" /></a>
</p>

<p align="center">
  <a href="./README.md">English</a> · <strong>Русский</strong> · <a href="./README.uk.md">Українська</a>
</p>

<h1 align="center">Криптоплатежи напрямую на ваш кошелёк</h1>

KeylessPay даёт бизнесу страницу для приёма криптоплатежей. Покупатели платят напрямую на кошелёк магазина. KeylessPay отслеживает транзакции в блокчейне и сообщает магазину, как меняется статус платежа.

## Три способа принимать оплату

- **Платёжная ссылка вручную.** Выставьте счёт и отправьте покупателю ссылку для разовой оплаты.
- **Страница оплаты KeylessPay через API.** Создавайте счета на своём сервере и направляйте покупателей на готовую страницу оплаты.
- **Оплата на своём сайте.** Показывайте реквизиты в собственном интерфейсе. Покупатель остаётся на вашем сайте, а ваш сервер управляет счётом и проверяет его статус через API KeylessPay.

**Что понадобится.** Настройте кошелёк KeylessPay. При интеграции через API ваш сервер создаёт счета и проверяет, оплачены ли они.

## Куда поступают средства

### Что такое кошелёк магазина?

![Расширение Chrome](https://img.shields.io/badge/%D0%A0%D0%B0%D1%81%D1%88%D0%B8%D1%80%D0%B5%D0%BD%D0%B8%D0%B5%20Chrome-31465F?style=flat&logo=googlechrome&logoColor=white) ![Мобильные приложения](https://img.shields.io/badge/%D0%9C%D0%BE%D0%B1%D0%B8%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5%20%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F-31465F?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iMi4yIiBzdHJva2UtbGluZWNhcD0icm91bmQiPjxyZWN0IHg9IjYuNSIgeT0iMi41IiB3aWR0aD0iMTEiIGhlaWdodD0iMTkiIHJ4PSIyIi8%2BPHBhdGggZD0iTTExIDE4aDIiLz48L3N2Zz4%3D)

Вы создаёте кошелёк KeylessPay на своём устройстве и храните закрытые ключи и фразу восстановления. Каждый счёт получает отдельный адрес из этого кошелька. По адресу KeylessPay связывает перевод со счётом.

<h3 align="center">Как проходит платёж</h3>

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/payment-flow-ru-compact.svg">
    <img src="./assets/payment-flow-ru.svg" alt="Магазин создаёт счёт через KeylessPay. Покупатель платит на адрес из кошелька магазина. KeylessPay отслеживает оплату в блокчейне. Сервер магазина запрашивает статус через API или получает подписанный вебхук.">
  </picture>
</p>

## Как подключить магазин

**Документация по интеграции будет доступна вместе с публичным запуском.**

1. **Создайте счёт на сервере.** Сохраните идентификатор счёта вместе с заказом. Направьте покупателя по готовой ссылке или покажите реквизиты в своём интерфейсе.
2. **Выберите, как получать статус платежа.** Каждый вариант работает самостоятельно:
   - **Подписанные вебхуки.** KeylessPay отправляет обновления на ваш сервер. Проверьте подпись, сопоставьте событие со счётом, обрабатывайте каждый ID события один раз и игнорируйте устаревшие обновления.
   - **Запрос статуса через API.** Ваш сервер запрашивает у KeylessPay текущий статус счёта. API можно использовать и вместе с вебхуками, чтобы уточнить статус в любой момент.

> [!IMPORTANT]
> **Выполняйте заказ только после того, как ваш сервер подтвердил, что счёт оплачен полностью или с переплатой.** Возврат покупателя со страницы оплаты, обнаружение перевода или недоплата сами по себе не подтверждают готовность заказа к выполнению.

**Первый тестовый платёж.** Создайте и оплатите счёт в тестовой среде, затем проверьте итоговый статус выбранным способом. Если используете вебхуки, настройте тестовый обработчик так, чтобы он обработал одно событие и ответил ошибкой. Когда KeylessPay повторит доставку, проверьте, что заказ выполнился только один раз.

---

Мы строим инфраструктуру для автоматизации криптоплатежей.
