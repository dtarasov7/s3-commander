# S3 Commander

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.11.0-orange)](CHANGELOG-rus.md)

S3 Commander - двухпанельный терминальный файловый менеджер для S3-совместимых хранилищ (Ceph, MinIO, AWS S3 и других совместимых endpoint'ов).

Приложение объединяет работу с локальной файловой системой и S3 в одном TUI-интерфейсе, поддерживает несколько endpoint'ов, версионирование объектов, закладки и безопасную загрузку конфигурации.

## Возможности

- Двухпанельный TUI-режим (локальная ФС и S3 рядом)
- Несколько S3 endpoint'ов в одном конфиге
- Копирование/перемещение/удаление между:
- local -> local
- local -> S3
- S3 -> local
- S3 -> S3
- Навигация по бакетам и объектам с фильтрацией и сортировкой
- Поддержка версий объектов:
- просмотр версий
- копирование/перемещение конкретной версии
- удаление конкретной версии
- очистка старых версий (с сохранением последней)
- Переключение versioning для бакета
- Закладки для путей FS и S3
- Режимы загрузки конфигурации:
- plaintext JSON-файл
- encrypted config file (с паролем)
- HashiCorp Vault

## Требования

- Python 3.9+ (рекомендуется)
- Пакеты Pip:
- `urwid`
- `boto3`
- `botocore`
- `requests`
- `cryptography` (только для режима зашифрованного конфига)

Установка зависимостей:

```bash
pip install urwid boto3 botocore requests cryptography
```

## Быстрый старт

1. Создайте `s3_config.json` (пример ниже).
2. Запустите приложение:

```bash
python s3-commander.py
```

## Конфигурация

Файл конфигурации по умолчанию: `s3_config.json`

Минимальный пример:

```json
{
  "endpoints": [
    {
      "name": "Local Ceph",
      "url": "http://localhost:7480",
      "access_key": "your-access-key",
      "secret_key": "your-secret-key"
    }
  ]
}
```

Дополнительные поля endpoint:

- `buckets`: статический список бакетов (если задан, используется как строгий список)
- `extra_buckets`: дополнительные бакеты, объединяемые с бакетами из API
- `ca_bundle`: путь к CA bundle для TLS-проверки

## Режимы запуска

### 1) Plaintext config (по умолчанию)

```bash
python s3-commander.py -c s3_config.json
```

### 2) Зашифрованный конфиг

Сначала зашифруйте конфиг:

```bash
python config_encryptor.py s3_config.json s3_config.json.enc
```

Запуск с зашифрованным файлом:

```bash
python s3-commander.py -e s3_config.json.enc
```

Программа запросит пароль для расшифровки.

### 3) HashiCorp Vault

```bash
python s3-commander.py \
  --vault-url http://127.0.0.1:8200 \
  --vault-path secret/data/s3commander \
  --vault-user <username>
```

Пароль Vault запрашивается интерактивно (или можно передать через `--vault-pass`, что менее безопасно).

## Горячие клавиши (основные)

- `Tab`: переключить активную панель
- `F2`: сортировка
- `F3`: просмотр
- `F4`: информация
- `F5`: копирование
- `F6`: перемещение
- `F7`: создать директорию (FS)
- `F8`: удалить
- `F9`: удалить старые версии (для выбранных versioned S3-объектов)
- `F10`: выход
- `F11`: переключить versioning бакета
- `/`: фильтр текущего списка
- `Ins`, `+`, `-`, `*`: управление выделением
- `Ctrl+V`: быстрый просмотр
- `Ctrl+B`: сохранить закладку
- `Alt+B`: открыть закладки

## Примечания по безопасности

- Не коммитьте учетные данные в открытом виде в Git.
- В shared-средах предпочтительны encrypted config или Vault.
- Передача секретов через аргументы CLI (например `--vault-pass`) может раскрывать их в истории shell/списке процессов.

## Архитектурные диаграммы

Исходники PlantUML находятся в каталоге `diagramms/`.

- `diagramms/architecture-context.puml`
- `diagramms/architecture-context-ru.puml`
- `diagramms/architecture-components.puml`
- `diagramms/architecture-components-ru.puml`
- `diagramms/architecture-config-loading.puml`
- `diagramms/architecture-config-loading-ru.puml`
- `diagramms/architecture-operation-flow.puml`
- `diagramms/architecture-operation-flow-ru.puml`

## Файлы проекта

- `s3-commander.py`: основное TUI-приложение
- `config_encryptor.py`: утилита для шифрования JSON-конфига
- `s3_config.json`: пример plaintext-конфига
- `s3_config.json.enc`: пример зашифрованного конфига
- `diagramms/`: архитектурные диаграммы в формате PlantUML

## Лицензия

MIT License. См. `LICENSE`.

## Автор

**Tarasov Dmitry**
- Email: dtarasov7@gmail.com

## Attribution
Части этого кода были сгенерированы с помощью ИИ.
