# Шаблон лабораторной работы — физпрактикум

Шаблон для оформления лабораторных работ по физике в Университете ИТМО.

## Возможности

- Автоматическая шапка с университетом и логотипом
- Поля: группа, студент, преподаватель, даты
- Нумерованные разделы (1., 2., ...)
- Вспомогательные функции для таблицы приборов

## Файлы

| Файл | Описание |
|------|----------|
| `itmo-physlab.typ` | Основной шаблон |
| `example.typ` | Пример использования |
| `example.pdf` | Пример скомпилированного PDF |
| `itmo-logo.png` | Логотип ИТМО |

## Параметры

| Параметр | Тип | По умолчанию | Описание |
|----------|-----|--------------|----------|
| `lab-number` | str | `""` | Номер лабораторной работы |
| `lab-title` | str | `"Название работы"` | Название работы |
| `group` | str | `""` | Номер группы |
| `student` | str | `""` | ФИО студента |
| `teacher` | str | `""` | ФИО преподавателя |
| `admission-date` | str | `""` | Дата допуска |
| `completion-date` | str | `""` | Дата выполнения |
| `acceptance-date` | str | `""` | Дата принятия отчёта |
| `font` | str | `"STIXGeneral"` | Основной шрифт |
| `banner-font` | str | `"PT Sans"` | Шрифт шапки |
| `form-font` | str | `"Arial"` | Шрифт полей |
| `logo` | str | `"itmo-logo.png"` | Путь к логотипу (или `none`) |

## Использование

### 1. Скопировать шаблон

```bash
# Скачать файл шаблона
curl -O https://raw.githubusercontent.com/botaemeveryday/reports/main/templates/physlab-itmo/itmo-physlab.typ
# Скачать логотип ИТМО
curl -O https://raw.githubusercontent.com/botaemeveryday/reports/main/templates/physlab-itmo/itmo-logo.png
```

### 2. Импортировать и использовать

[см. пример](example.typ)

### 3. Скомпилировать

```bash
typst compile my-report.typ
```

## Лицензия

[MIT](../../LICENSE.md)
