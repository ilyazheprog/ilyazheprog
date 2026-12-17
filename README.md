[![Ilya Zhenetskij · Python backend developer](assets/header.svg)](https://ilyazheprog.com/en)

**English** · [Русский](https://github.com/ilyazheprog/ilyazheprog/blob/main/README.ru.md) &nbsp; / &nbsp; [Portfolio](https://ilyazheprog.com/en) · [Résumé](https://ilyazheprog.com/en/cv) · [Message me](https://t.me/ilyazheprog_blog?direct)

I build Python APIs, Telegram bots and CRM integrations. I like working on the part that gets tricky after launch. What happens when a customer taps twice, a server restarts or a webhook arrives a day late?

**Remote only · UTC+7** &nbsp; [hello@ilyazheprog.com](mailto:hello@ilyazheprog.com)

## From a booking race to a database experiment

[**SlotLedger**](https://github.com/ilyazheprog/slotledger) · Python, FastAPI, PostgreSQL

100 clients try to reserve one studio and one camera. Run the race, replay the winning request and check that a failed reschedule preserves the original booking. [See the booking lab](https://github.com/ilyazheprog/slotledger/blob/main/docs/race.png)

[**PgTrial**](https://github.com/ilyazheprog/pgtrial) · Go, PostgreSQL

Take the status codes from that race and replay receipt lookups with and without a composite index. The report includes raw timings, query plans and a control run to measure noise. [See the report](https://github.com/ilyazheprog/pgtrial/blob/main/examples/report.png)

## A mailbox with human approval

[**Mailu MCP**](https://github.com/ilyazheprog/mailu-mcp) · TypeScript, Python, IMAP, SMTP

An assistant drafts a reply. You sign it, then the meeting time changes. [Try sending the edited message](https://ilyazheprog.com/en/cases/mailu-mcp#demo) and see why the signature needs to match the exact revision.

## More projects

### [Why](https://github.com/ilyazheprog/why) · Go, Linux

A command fails. Put `why` in front of it to see which system call failed and what to check next. For example, a server that cannot bind to a port may be competing with a process that's already listening there.

[See example reports](https://github.com/ilyazheprog/why#examples) · [Download a release](https://github.com/ilyazheprog/why/releases/latest)

### [Telegram Outbox](https://github.com/ilyazheprog/telegram-outbox-demo) · Python, SQLite

One order can produce two messages. Step through a lost acknowledgment and watch the queue, the order count and the recipient’s inbox change independently.

[Run the four scenarios in your browser](https://ilyazheprog.com/en/blog/telegram-bots#outbox) · [Read the tests](https://github.com/ilyazheprog/telegram-outbox-demo/blob/main/test_outbox.py)

### [CRM Webhook](https://github.com/ilyazheprog/crm-webhook-demo) · Python, HTTP, SQLite

Close a deal, resend the original form and deliver an older status. The receiver should keep one deal and preserve the latest status.

[Try it in your browser](https://ilyazheprog.com/en/api-integration#demo) · [Inspect the receiver](https://github.com/ilyazheprog/crm-webhook-demo/blob/main/crm.py)

### [Easy Dev CLI](https://github.com/ilyazheprog/Easy-Dev-CLI) · Python, Click

An experimental terminal tool that streams code suggestions and can use selected files as context. Each project can have its own model settings.

## Working together

I use FastAPI, PostgreSQL, Redis and Docker. For a project estimate, send me one example of a task your team does by hand, the tools involved and the result you need. Please leave out customer data and credentials.

[Project inquiries](mailto:hello@ilyazheprog.com) · [Remote roles](mailto:me@ilyazheprog.com) · [Codewars](https://www.codewars.com/users/Ilya484) · [VK](https://vk.com/ilyazheprog)
