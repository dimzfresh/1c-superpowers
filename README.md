# 1c-superpowers

16 навыков для разработки и ревью на 1С в Claude Code, Cursor и Codex. Агент разбирает изменения в BSL, сверяет их с метаданными и указывает, какие проверки ещё нужны.

[Навыки](skills/) · [Примеры задач](scenarios/) · [GitLab CI](ci/) · [Статья на Инфостарте](https://infostart.ru/1c/articles/2807107/)

## Установка

```sh
npx skills add dimzfresh/1c-superpowers
```

Из локального клона для Cursor запустите `sh scripts/install.sh`, для Claude Code — `claude --plugin-dir .`. При ручной установке сохраните весь каталог `skills/`.

## Ревью

> Проверь изменённые процедуры проведения. Покажи, где читаются остатки, какие регистры блокируются и как проверить перепроведение.

Для [ревью фрагмента](skills/1c-review/) достаточно кода. Для доработки нужна [выгрузка или MCP с метаданными](skills/1c-review/facts.md). Скрипт читает выгрузки Конфигуратора и EDT без подключения к базе.

```sh
python3 skills/1c-review/scripts/config_facts.py info ./export
```

## Проверка набора

```sh
python3 -m unittest discover -s tests -v
python3 scripts/context_budget.py
```

[Прогон 1.3.0](evals/transcripts_v130/RESULTS.md) — в восьми сценариях по три повтора обе группы прошли 24 из 24 проверок. [Другие замеры](evals/) · [Как добавить кейс](CONTRIBUTING.md)

Спасибо [McSim](https://github.com/McSim) за [разбор расширений](https://github.com/dimzfresh/1c-superpowers/issues/1) и [правки](https://github.com/dimzfresh/1c-superpowers/pull/2).
