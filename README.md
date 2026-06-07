<div align="center">
    <picture>
    <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="banner-light.svg">
    <img alt="reports preview" src="banner-light.svg">
    </picture>
</div>

Шаблоны учебных работ и отчётов для Университета ИТМО на [Typst](https://typst.app).

## Шаблоны

| Превью | Шаблон | Скачать |
|:------:|--------|---------|
| <a href="templates/physlab-itmo/"><img src="templates/physlab-itmo/preview.png" width="150" alt="Лабораторная работа"></a> | **Лабораторная работа — физпрактикум**<br>Физический факультет, ФТМФ. Реквизиты, нумерованные разделы, таблица приборов.<br>[Подробнее →](templates/physlab-itmo/README.md) | [шаблон](templates/physlab-itmo/itmo-physlab.typ)<br>[пример](templates/physlab-itmo/example.typ)<br>[pdf](templates/physlab-itmo/example.pdf) |
| <a href="templates/title-page/"><img src="templates/general-itmo/preview.png" width="150" alt="Титульный лист"></a> | **Титульный лист**<br>Для курсовых, отчётов, рефератов. Шапка, реквизиты, подвал с годом.<br>[Подробнее →](templates/title-page/README.md) | [шаблон](templates/title-page/itmo-title.typ)<br>[пример](templates/title-page/example.typ)<br>[pdf](templates/title-page/example.pdf) |

## Установка Typst

| Платформа | Команда |
|-----------|---------|
| macOS | `brew install typst` |
| Windows (winget) | `winget install --id Typst.Typst` |
| Windows (Chocolatey) | `choco install typst` |
| Arch Linux | `sudo pacman -S typst` |
| Debian / Ubuntu | `sudo apt install typst` *(на старых версиях — `sudo snap install typst`)* |
| Любая ОС с Rust | `cargo install --locked typst-cli` |

Проверка: `typst --version` — должна показать версию (например, `0.14.x`). \
Доступность в дистрибутивах Linux — на [repology.org/project/typst](https://repology.org/project/typst/versions).

<details>
<summary>Без пакетного менеджера (ручная установка)</summary>

1. Скачайте архив для своей платформы со [страницы загрузки](https://typst.app/download) или из [GitHub Releases](https://github.com/typst/typst/releases).
2. Распакуйте. Бинарник — `typst` (в Windows — `typst.exe`); положите его в удобную папку.
3. Добавьте эту папку в переменную окружения `PATH`, чтобы вызывать `typst` из любого места.

Обновление для winget/Homebrew/ручной установки: `typst update`.
</details>

## Шрифты

Шаблоны используют **PT Sans** (шапка), **Arial** (реквизиты) и **STIXGeneral** (основной текст). Если шрифта нет в системе, Typst подставит похожий — вёрстка не сломается. Любой шрифт можно переопределить параметром (см. README шаблона).

- **PT Sans** — бесплатно на [Google Fonts](https://fonts.google.com/specimen/PT+Sans) (OFL).
- **STIX** — [stixfonts.org](https://www.stixfonts.org/) или Google Fonts (*STIX Two Text*).
- **Arial** — уже есть в Windows и macOS. В Linux: `sudo apt install ttf-mscorefonts-installer` (либо `fonts-liberation` — метрически совместимая замена).


<details>
<summary>Установка шрифтов</summary>

#### macOS
```bash
# PT Sans
brew install --cask font-pt-sans

# STIX Two Text
brew install --cask font-stix-two-text

# Arial уже есть в системе
```

#### Linux (Ubuntu/Debian)
```bash
# PT Sans
sudo apt install fonts-pt-sans

# STIX
sudo apt install fonts-stix

# Arial (или метрически совместимая Liberation Sans)
sudo apt install ttf-mscorefonts-installer  # Arial
# или
sudo apt install fonts-liberation           # альтернатива
```

#### Linux (Arch)
```bash
sudo pacman -S ttf-pt-sans ttf-stix ttf-liberation
```

#### Windows
```bash
# через Chocolatey
choco install googlefonts-pt-sans
choco install stixfonts

# Arial уже есть в системе
```

### Альтернатива: загрузка шрифтов через npx

```bash
# скачать PT Sans
npx download-cli https://github.com/google/fonts/raw/main/ofl/ptsans/PTSans-Regular.ttf -o fonts/
npx download-cli https://github.com/google/fonts/raw/main/ofl/ptsans/PTSans-Bold.ttf -o fonts/

# скачать STIX Two Text
npx download-cli https://github.com/stipub/stixfonts/raw/master/STIXTwoText-Regular.otf -o fonts/
npx download-cli https://github.com/stipub/stixfonts/raw/master/STIXTwoText-Bold.otf -o fonts/
```

### Проверка установленных шрифтов

```bash
typst fonts | grep -i "pt sans\|stix\|arial"
```

</details>

Если шрифта нет в системе, Typst подставит похожий — вёрстка не сломается. Любой шрифт можно переопределить параметром.

## Компиляция

```bash
# создаст PDF рядом с исходником
typst compile templates/physlab-itmo/example.typ

# свой путь вывода
typst compile example.typ report.pdf

# живой пересбор при каждом сохранении
typst watch example.typ
```

## Лицензия

Распространяется под лицензией MIT. См. [LICENSE.md](LICENSE.md).