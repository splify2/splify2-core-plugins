# Базовые плагины прежней панели LuCI

> Прежняя панель splify2 скоро закроется. Проект переходит на [SteerUI](https://github.com/splify2/releases/tree/steerui-dist). Подробности перехода для текущих пользователей появятся здесь.

Пакет `splify2` 26.11 устанавливает эти плагины на роутер с OpenWrt. Подписанные архивы `.s2p` и [индекс](https://splify2.github.io/splify2-core-plugins/index.json) опубликованы в ветке [gh-pages](https://github.com/splify2/splify2-core-plugins/tree/gh-pages).

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/splify2-core-plugins/issues) · [CloudTips](https://pay.cloudtips.ru/p/fb925110) · [Криптовалюта](#поддержать-проект)

## Быстрый старт

Откройте **Сервисы → splify2 → Плагины**. Для проверки по SSH выполните на роутере `steer plugin list`. Команда `steer plugin status backup` покажет состояние плагина резервного копирования и проверит его файлы.

## Поддержка

Задайте вопрос в [Telegram](https://t.me/ssplify). В [GitHub Issues](https://github.com/splify2/splify2-core-plugins/issues) укажите ID и версию плагина, версию панели и текст ошибки установки.

## Поддержать проект

[Поддержать через CloudTips](https://pay.cloudtips.ru/p/fb925110)

<details>
<summary>Донаты в криптовалюте</summary>

**Bitcoin (BTC)**

`bc1q0d2j8zgrfnr33j83y9hza3mk0py8xtpzg5wxxv`

<img src="docs/img/donate-btc.png" width="160" alt="QR для Bitcoin">

**TON и USDT в сети TON**

`UQA_zsyjS1uVC4r0aGfCiY6skZvMsqeeUb7K425eq42KYVai`

<img src="docs/img/donate-ton.png" width="160" alt="QR для TON и USDT в сети TON">

В кошельке выберите Toncoin (TON) или USDT. Отправляйте USDT только в сети TON. Сети Ethereum и Tron для этого адреса не подходят.

**ETH только в сети Ethereum**

`0xD6dc71Eba770A4527a94FBa9D369cf6f2B2CFB15`

<img src="docs/img/donate-eth.png" width="160" alt="QR для ETH в сети Ethereum">

</details>

## Состав

| ID | Назначение |
|---|---|
| `andromeda`, `lang-ru`, `lang-en` | Интерфейс и переводы |
| `autoapply`, `backup` | Применение настроек и резервные копии |
| `group-check`, `node-check` | Проверка групп и узлов |
| `lists-catalog`, `subscriptions` | Списки сервисов и подписки |
| `updater` | Обновление ядра и прежней панели |

Пакет хранит архивы в `/usr/share/splify2/seed/`. При обновлении панели удалённый вручную плагин не вернётся. Установите его заново на вкладке **Плагины**.

## Документация

[Исходники плагинов](https://github.com/splify2/splify2/tree/main/plugins) · [Andromeda](https://github.com/splify2/andromeda) · [Формат индекса](https://github.com/splify2/plugin-sdk/blob/main/docs/index.md)

## Лицензия

В индексе для `lang-ru` и `lang-en` указана MIT. Общая лицензия для остальных плагинов не указана.
