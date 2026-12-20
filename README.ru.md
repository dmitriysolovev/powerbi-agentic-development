# Агентная разработка в Power BI

Практические уроки о том, как делать семантические модели и отчёты Power BI вместе с ИИ-агентами: проекты PBIP, VS Code, GitHub Copilot, MCP-серверы и Git.

Автор: [Дмитрий Соловьев](https://www.linkedin.com/in/dmitriisolovev/), Microsoft Certified Trainer.

🇬🇧 [English version](README.md)

## Уроки

| № | Урок | Что делаем | PDF |
|---|---|---|---|
| 1 | [Используем кнопку Open in VS Code в Power BI Desktop](01-open-in-vs-code/README.ru.md) | Открываем проект Power BI в VS Code с GitHub Copilot, даём агенту собрать модель и отчёт, возвращаем изменения в Desktop и ничего не теряем | [На русском](01-open-in-vs-code/open-in-vs-code-ru.pdf) · [На английском](01-open-in-vs-code/open-in-vs-code-en.pdf) |

## Что понадобится

| Инструмент | Ссылка |
|---|---|
| Power BI Desktop, релиз за декабрь 2026 или новее | [Microsoft Store](https://aka.ms/pbidesktopstore) или [Download Center](https://www.microsoft.com/download/details.aspx?id=58494) |
| Visual Studio Code | [Скачать](https://code.visualstudio.com/download) |
| Git для Windows | [Скачать](https://git-scm.com/install/windows) |
| Node.js 18 или новее, нужен MCP-серверу | [Скачать](https://nodejs.org/en/download) |
| GitHub Copilot | [Тарифы и регистрация](https://github.com/features/copilot/plans) |

## Прежде чем пускать агента в реальный проект

- Сначала коммит. Изменения агента в модели могут быть необратимыми.
- Метаданные модели и результаты запросов попадают к провайдеру LLM. Уточните правила заказчика заранее.
- Начните с учебного отчёта, а не с отчёта заказчика.

## Ещё от IQBI

- Курсы по Power BI и аналитике данных: [iqbi.pro](https://iqbi.pro)
- Telegram: [t.me/iqbischool](https://t.me/iqbischool)
- YouTube: [youtube.com/@IQBIschool](https://www.youtube.com/@IQBIschool)

Нашли ошибку, или какой-то шаг у вас работает иначе? Создайте [issue](../../issues) и укажите версию Power BI Desktop.
