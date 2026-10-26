# Команды

[← Совместимость](COMPATIBILITY.md) · [Главная](WIKI.md) · [Справочник пресетов →](PRESET_REFERENCE.md)

Команда `/terrano` работает только в измерении с генератором Terrano.

| Команда | Назначение | Доступ |
|---|---|---|
| `/terrano query` | Показывает рельеф, климат, высоту, реку, эрозию и sediment в текущей точке | Любой игрок |
| `/terrano locate <terrain> [radius]` | Асинхронно ищет тип местности | Любой игрок |
| `/terrano preset list` | Показывает встроенные и локальные ID пресетов | Любой игрок |
| `/terrano preset show <id>` | Показывает название, описание и read-only состояние пресета | Любой игрок |
| `/terrano data` | Сообщает число загруженных биомов, configured features и шаблонов деревьев | Любой игрок |
| `/terrano debug` | Показывает собранную статистику времени генерации | Любой игрок |
| `/terrano debug reset` | Сбрасывает статистику времени | Уровень прав 2 |
| `/terrano benchmark [samples]` | Запускает затратный асинхронный benchmark выборок рельефа | Уровень прав 2 |
| `/terrano verify` | Генерирует и проверяет диагностические чанки | Уровень прав 2 |

## Примеры

```text
/terrano query
```

Показывает значения в текущей точке. Полезно, если нужно понять, почему здесь лес, река, гора или болото.

```text
/terrano locate mountains 2000
/terrano locate volcano 5000
/terrano locate river 1000
```

Ищет тип местности Terrano в радиусе. Подсказки включают `mountains`, `mountain_chain`, `volcano`, `river`, `lake`, `coast`, `badlands` и другие зарегистрированные типы.

```text
/terrano preset list
/terrano preset show terrano:beautiful
/terrano preset show local:my_server
```

Показывает доступные пресеты и их состояние.

```text
/terrano data
```

Проверяет, что биомы, features и шаблоны деревьев загрузились.

```text
/terrano debug
/terrano debug reset
```

Показывает и сбрасывает статистику этапов генерации. Полезно при поиске узкого места.

```text
/terrano benchmark 200
```

Запускает асинхронный benchmark выборок рельефа. Может быть тяжёлым; не используйте на живом сервере без необходимости.

```text
/terrano verify
```

Генерирует и проверяет диагностические чанки. Команда может работать долго и создавать местность далеко от игроков. Лучше использовать в тестовом мире.

## Поиск биомов и структур

`/terrano locate` ищет **типы рельефа Terrano**, а не записи реестров биомов или структур.

Для биомов и структур используйте:

```text
/locate biome minecraft:forest
/locate structure minecraft:village_plains
/locate structure minecraft:stronghold
```

Или совместимый компас: Nature's Compass, Explorer's Compass.

## Права

- `query`, `locate`, `preset list`, `preset show`, `data`, `debug` доступны любому игроку.
- `debug reset`, `benchmark`, `verify` требуют уровень прав 2 (оператор).

## Если команда не работает

1. Убедитесь, что вы в мире Terrano.
2. Проверьте, что Terrano и Nodalith загрузились.
3. Проверьте права на команду.
4. Посмотрите `latest.log` на ошибки.

