<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=java-selenium-example">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# Пример проекта для Java Selenium

[![CI](https://github.com/hexlet-components/java-selenium-example/actions/workflows/javaci.yml/badge.svg)](https://github.com/hexlet-components/java-selenium-example/actions/workflows/javaci.yml)
[![Check](https://github.com/hexlet-components/java-selenium-example/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/java-selenium-example/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=java-selenium-example), образовательного проекта.

Этот пример показывает минимальную структуру проекта с Selenium и JUnit. В проекте два простых теста: проверка заголовка страницы и проверка текста элемента. Оба наследуются от `BaseTest`, который создаёт браузер перед каждым тестом и закрывает его после.

## Структура проекта

```text
java-selenium-example/
├── .github/
│   └── workflows/
│       └── javaci.yml
├── build.gradle.kts
├── settings.gradle.kts
├── gradle/
│   └── libs.versions.toml
├── Makefile
└── src/
    └── test/
        └── java/
            └── example/
                ├── BaseTest.java
                ├── SmokeTest.java
                └── ElementTest.java
```

## Как запустить тесты

1. Установить JDK и Gradle по инструкции: <https://github.com/Hexlet/ru-instructions/blob/main/java.md>
2. Перейти в каталог _java-selenium-example_
3. Установить зависимости:

```bash
make install
```

4. Запустить тесты:

```bash
make test
```

После запуска Gradle создаст каталог _build/_ и выведет статус `BUILD SUCCESSFUL`. Отчёт о прогоне лежит в _build/reports/tests/test_.

Браузер по умолчанию запускается без окна. Чтобы посмотреть, что делает тест, окно включается переменной окружения:

```bash
HEADLESS=false make test
```

## Прогон в CI

Пайплайн описан в _.github/workflows/javaci.yml_ и делает три шага: ставит JDK, прогоняет `./gradlew test spotlessCheck` и выкладывает отчёт о тестах как артефакт сборки. Дисплея на раннере нет, поэтому браузер там идёт без окна.

Драйвер отдельно ставить не нужно: Selenium Manager сам подбирает и кеширует chromedriver под установленный Chrome. Если подходящего Chrome в системе нет, он скачивает сборку Chrome for Testing. Первый запуск из-за этого дольше остальных.
