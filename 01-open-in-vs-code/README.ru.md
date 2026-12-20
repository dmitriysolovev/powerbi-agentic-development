# Урок 1. Используем кнопку Open in VS Code в Power BI Desktop

🇬🇧 [In English](README.md) · [Все уроки](../README.ru.md)

**Скачать урок:** [PDF на русском](open-in-vs-code-ru.pdf) · [PDF на английском](open-in-vs-code-en.pdf)

## Чему вы научитесь

- открывать проект Power BI в VS Code вместе с GitHub Copilot
- понимать, что агент просит разрешить, и вовремя говорить «нет»
- проверять спецификацию до того, как агент начнёт строить отчёт
- возвращать изменения в Desktop и ничего не терять

## Маршрут

| Часть | Шаги |
|---|---|
| Готовим | 1. Сохраните отчёт как проект (.pbip)<br>2. Проверьте Desktop Bridge |
| Подключаем | 3. Нажмите Open in VS Code<br>4. Ответьте на вопрос о доверии<br>5. Установите плагин Power BI Authoring<br>6. Проверьте контекст проекта<br>7. Войдите в GitHub Copilot |
| Работаем | 8. Отправьте простой запрос<br>9. Проверьте результат и выберите LLM<br>10. Проверьте спецификацию до запуска |
| Возвращаем | 11. Примените внешние изменения<br>12. Проверьте расход кредитов Copilot |

## Порядок сохранения

Правки модели сразу попадают в открытый Desktop. Правки отчёта пишутся в файлы на диске, и Desktop их перечитывает. Поэтому порядок важен:

1. Агент изменил модель: сохраните проект в Desktop до работы над отчётом.
2. Агент изменил файлы отчёта: примените внешние изменения, не сохраняйте поверх.
3. Проверьте результат и сделайте коммит в Git.

## Промпты из урока

Разминка:

```text
Describe tables in Power BI Report
```

Модель и отчёт:

```text
The pbip you are connected to contains standard Contoso tables. Create a model
and a standard sales report to analyse sales trends and make a year-over-year
comparison. I am also interested in identifying the top 5 best-performing
products in each category. Please note: there are different currencies. Consider
USD as the main one and use data from the currency conversion table to convert
all amounts to USD.
```

## Что получилось

![Готовый отчёт: страница Sales Overview и таблица Sales Metrics с папками мер](images/result.png)

1. Связи между таблицами
2. Описания таблиц
3. Таблица-заглушка для мер
4. Базовые меры: продажи, сравнение с прошлым годом и Top N, по папкам, с описаниями и форматами
5. Две страницы отчёта: ровно, но страшненько :)

## Что не класть в Git

Добавьте эти строки в `.gitignore` своего проекта PBIP. Первые две Power BI добавляет сам. Третий файл создаёт Open in VS Code, в нём данные подключения с вашего компьютера.

```gitignore
**/.pbi/localSettings.json
**/.pbi/cache.abf
.github/instructions/pbicontext.instructions.md
```
