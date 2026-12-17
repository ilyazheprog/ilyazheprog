[![Илья Женецкий · Python-разработчик](assets/header.svg)](https://ilyazheprog.com)

[English](README.md) · **Русский** &nbsp; / &nbsp; [Портфолио](https://ilyazheprog.com) · [Резюме](https://ilyazheprog.com/cv) · [Написать бесплатно](https://t.me/ilyazheprog_blog?direct)

Пишу API на Python, разрабатываю Telegram-ботов и интегрирую их с CRM. Мне особенно интересны задачи, которые проявляются после запуска. Что будет, если клиент нажмёт кнопку дважды, сервер перезапустится или вчерашнее событие придёт сегодня?

**Только удалённо · UTC+7** &nbsp; [hello@ilyazheprog.com](mailto:hello@ilyazheprog.com)

## От гонки за бронь до эксперимента с базой

[**SlotLedger**](https://github.com/ilyazheprog/slotledger/blob/main/README.ru.md) · Python, FastAPI, PostgreSQL

Сто клиентов пытаются забронировать студию и камеру на один час. Можно повторить запрос победителя и проверить, как при неудачном переносе сохраняется прежняя бронь. [Найти победителя среди 100 клиентов](https://ilyazheprog.com/cases/slotledger#demo) · [Скриншот стенда](https://github.com/ilyazheprog/slotledger/blob/main/docs/race.png)

[**PgTrial**](https://github.com/ilyazheprog/pgtrial/blob/main/README.ru.md) · Go, PostgreSQL

На кодах ответов из этого эксперимента сравниваю поиск квитанций с составным индексом и без него. В репозитории есть планы запросов, исходные замеры и контрольный прогон. [Сравнить замеры в браузере](https://ilyazheprog.com/cases/pgtrial#demo) · [Посмотреть отчёт](https://github.com/ilyazheprog/pgtrial/blob/main/examples/report.png)

## Почта с подтверждением отправки

[**Mailu MCP**](https://github.com/ilyazheprog/mailu-mcp/blob/main/README.ru.md) · TypeScript, Python, IMAP, SMTP

Помощник подготовил ответ, вы его подписали, а затем время встречи изменилось. [Попробуйте отправить письмо после правки](https://ilyazheprog.com/cases/mailu-mcp#demo) и проверьте, как сервер отреагирует на старую подпись.

## Другие проекты

### [Why](https://github.com/ilyazheprog/why) · Go, Linux

Если команда завершается с ошибкой, поставьте перед ней `why`. Утилита покажет, какой системный вызов не прошёл и что проверить. Например, запуску сервера может мешать другой процесс, который уже занял порт.

[Примеры диагностики](https://github.com/ilyazheprog/why#examples) · [Скачать релиз](https://github.com/ilyazheprog/why/releases/latest)

### [Telegram Outbox](https://github.com/ilyazheprog/telegram-outbox-demo) · Python, SQLite

Почему менеджер получил два уведомления об одном заказе? В сценарии с потерей ответа можно по шагам сравнить число заявок, очередь и сообщения у менеджера.

[Пройти четыре сценария в браузере](https://ilyazheprog.com/blog/telegram-bots#outbox) · [Посмотреть тесты](https://github.com/ilyazheprog/telegram-outbox-demo/blob/main/test_outbox.py)

### [CRM Webhook](https://github.com/ilyazheprog/crm-webhook-demo) · Python, HTTP, SQLite

Закройте сделку, повторите отправку формы и пришлите старый статус. В CRM должна остаться одна сделка с последним статусом.

[Попробовать в браузере](https://ilyazheprog.com/api-integration#demo) · [Посмотреть обработчик](https://github.com/ilyazheprog/crm-webhook-demo/blob/main/crm.py)

### [Easy Dev CLI](https://github.com/ilyazheprog/Easy-Dev-CLI) · Python, Click

Экспериментальная утилита для работы с кодом в терминале. Выводит ответ модели по мере генерации, учитывает выбранные файлы и хранит настройки отдельно для каждого проекта.

## Как со мной работать

Использую FastAPI, PostgreSQL, Redis и Docker. Для оценки проекта пришлите пример ручной операции, названия сервисов и желаемый результат. Данные клиентов и ключи доступа оставьте у себя.

[Заказать проект](mailto:hello@ilyazheprog.com) · [Предложить удалённую работу](mailto:me@ilyazheprog.com) · [Codewars](https://www.codewars.com/users/Ilya484) · [ВКонтакте](https://vk.com/ilyazheprog)
