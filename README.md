# Прогрев Telegram-чатов через Deskgram 2

Модуль прогрева чатов в Deskgram 2 помогает выстраивать пары аккаунтов, прогревать между ними диалоги, контролировать статистику, сообщения и список связок перед более активными маршрутами. Это полезно, когда подготовка идет не только на уровне аккаунта, но и на уровне самих диалогов и чатовых взаимодействий.

[Главный хаб Deskgram 2](https://github.com/Deskgram-2/deskgram-2-telegram-automation) · [Сайт](https://deskgram2.com/) · [Telegram-бот](https://t.me/DG2welcomebot) · [Web preview](https://deskgram2.com/web-preview?path=%2Fapp-demo%2F&lang=ru)

## Интерактивный Web Preview

[![Interactive Demo](https://img.shields.io/badge/DEMO-Try_in_Browser-brightgreen?style=for-the-badge&logo=google-chrome)](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Ffunctions%2Fwarming_chat&lang=ru)

Попробовать модуль в браузере: [Открыть веб-превью](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Ffunctions%2Fwarming_chat&lang=ru)

Так можно заранее посмотреть пары аккаунтов, статистику и вкладки сообщений до реального запуска сценария прогрева.

## Скриншоты

![Основной экран](assets/screenshots/chat-warmup__main__ru.png)

![Статистика](assets/screenshots/chat-warmup__stats__ru.png)

![Пары аккаунтов](assets/screenshots/chat-warmup__pairs__ru.png)

![Вкладка сообщений](assets/screenshots/chat-warmup__messages__ru.png)

## Кратко о модуле

| Параметр | Что внутри |
|---|---|
| Основная задача | Прогрев диалогов и чатовых связок между аккаунтами |
| Важные блоки | Пары аккаунтов, статистика, сообщения, настройки |
| Полезен для | Подготовки чатовых маршрутов перед более активными сценариями |
| Связанные модули | Продвинутый прогрев, Сообщения в чаты, Рассылка в ЛС |

## Что умеет модуль

- собирать и вести пары аккаунтов для чатового прогрева;
- показывать статистику успеха, ошибок и количества сообщений;
- управлять блоками аккаунтов, настроек и сообщений;
- использовать чатовый прогрев как отдельную ступень подготовки;
- снижать резкость перехода к более активным execution-маршрутам.

## Быстрый старт

1. Подготовьте пары аккаунтов.
2. Настройте параметры прогрева и сообщения.
3. Запустите сценарий и следите за статистикой.
4. Корректируйте сетку пар по ходу работы.
5. Переводите прогретые аккаунты в следующий execution-слой.

## Где этот модуль особенно полезен

- [Продвинутый прогрев](https://github.com/Deskgram-2/telegram-advanced-warmup-deskgram), если нужен более широкий preparatory-layer вокруг аккаунтов;
- [Сообщения в чаты](https://github.com/Deskgram-2/telegram-group-messaging-deskgram), если после прогрева идут групповые касания;
- [Рассылка в ЛС](https://github.com/Deskgram-2/telegram-direct-messaging-deskgram), если дальше нужен более прямой диалоговый маршрут;
- [Панель аккаунтов](https://github.com/Deskgram-2/telegram-account-manager-deskgram), если пары и подготовка живут в общей сетке аккаунтов.

## Что выбрать: прогрев чатов или продвинутый прогрев аккаунтов

| Если задача такая | Лучше использовать |
|---|---|
| Нужно прогреть именно диалоговые связи и пары аккаунтов | `Прогрев чатов` |
| Нужен более широкий preparatory-layer на уровне аккаунтов | [Продвинутый прогрев](https://github.com/Deskgram-2/telegram-advanced-warmup-deskgram) |
| Важна подготовка чатовых взаимодействий | `Прогрев чатов` |
| Нужен общий прогрев сетки без фокуса на чатовых парах | `Продвинутый прогрев` |

## Смежные репозитории

- [Главный хаб Deskgram 2](https://github.com/Deskgram-2/deskgram-2-telegram-automation)
- [Продвинутый прогрев](https://github.com/Deskgram-2/telegram-advanced-warmup-deskgram)
- [Сообщения в чаты](https://github.com/Deskgram-2/telegram-group-messaging-deskgram)
- [Рассылка в ЛС](https://github.com/Deskgram-2/telegram-direct-messaging-deskgram)
- [Панель аккаунтов](https://github.com/Deskgram-2/telegram-account-manager-deskgram)

## FAQ

### Можно ли сначала посмотреть интерфейс до запуска?

Да. В веб-превью уже можно посмотреть пары аккаунтов, статистику и вкладки сообщений.

### Это заменяет обычный прогрев аккаунтов?

Нет. Здесь акцент на диалоговых связках и чатовых взаимодействиях, а не на общем preparatory-layer аккаунтов.
