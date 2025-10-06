# Технические детали мода / Technical Details

## Русский

### Важно: Локализация указов категории campaigns в Stellaris 4.0+

При создании указов категории `campaigns` в Stellaris версии 4.0 и выше необходимо учитывать особенность работы локализации:

**Правило:**
- **Имя указа в коде:** без префикса "edict_"
  ```
  alloys_boost = {
      resources = {
          category = campaigns
          ...
      }
  }
  ```

- **Ключ локализации:** с префиксом "edict_"
  ```
  l_russian:
   edict_alloys_boost:0 "Название указа"
   edict_alloys_boost_desc:0 "Описание указа"
  ```

**Почему так:** Игра автоматически добавляет префикс "edict_" при поиске локализации для указов категории campaigns.

**Пример из базовой игры:**
- Код: `fear_campaign = { ... }`
- Локализация: `edict_fear_campaign:0 "Fear Campaign"`

### Модификатор сплавов

Для увеличения базового производства сплавов используется модификатор:
```
country_base_alloys_produces_add = 500
```

Этот модификатор добавляет фиксированное количество сплавов в месяц. Значение 500 означает +500 сплавов.

**Другие доступные модификаторы сплавов:**
- `country_alloys_produces_mult` - процентное увеличение производства сплавов
- `planet_metallurgists_alloys_produces_add` - увеличение производства для металлургов на планете
- `planet_metallurgists_alloys_produces_mult` - процентный множитель для производства металлургов
- `country_base_alloys_produces_mult` - процентный множитель базового производства

### Структура файлов мода

```
my_alloys/
├── descriptor.mod                              # Описание мода
├── common/
│   └── edicts/
│       └── 00_alloys_boost_edicts.txt         # Определение указа
└── localisation/
    ├── english/
    │   └── alloys_boost_l_english.yml         # Английская локализация
    ├── russian/
    │   └── alloys_boost_l_russian.yml         # Русская локализация
    └── simp_chinese/
        └── alloys_boost_l_simp_chinese.yml    # Китайская локализация
```

### Требования к файлам локализации

**Важно:** Все файлы `.yml` должны быть в кодировке **UTF-8 с BOM** (Byte Order Mark).

Без BOM локализация не будет работать - в игре будут отображаться технические названия вместо переведенного текста.

### Параметры указа

**Категория:** `campaigns` - указы этой категории:
- Используют энергию в качестве ресурса
- Имеют бесконечную длительность (`length = -1`)
- Не требуют технологий для разблокировки

**Альтернативные категории:**
- `edicts` - обычные указы (используют единство)
- `unity_ambitions` - амбиции единства

### О сплавах в Stellaris

Сплавы (Alloys) - ключевой стратегический ресурс в Stellaris, используемый для:
- Постройки космических кораблей
- Строительства звездных баз и их модулей
- Улучшения планетарных зданий
- Создания мегаструктур

Базовое производство сплавов идёт через:
- Металлургов (Metallurgists) на планетах
- Горнодобывающие станции с определёнными модификаторами
- Специальные здания (например, Alloy Foundry)

---

## English

### Important: Campaign Edicts Localization in Stellaris 4.0+

When creating `campaigns` category edicts in Stellaris version 4.0 and above, you need to account for a specific localization behavior:

**Rule:**
- **Edict name in code:** without "edict_" prefix
  ```
  alloys_boost = {
      resources = {
          category = campaigns
          ...
      }
  }
  ```

- **Localization key:** with "edict_" prefix
  ```
  l_english:
   edict_alloys_boost:0 "Edict Name"
   edict_alloys_boost_desc:0 "Edict Description"
  ```

**Why:** The game engine automatically adds the "edict_" prefix when looking up localization for campaigns category edicts.

**Example from base game:**
- Code: `fear_campaign = { ... }`
- Localization: `edict_fear_campaign:0 "Fear Campaign"`

### Alloys Modifier

To increase base alloys production, use the modifier:
```
country_base_alloys_produces_add = 500
```

This modifier adds a fixed amount of alloys per month. A value of 500 means +500 alloys.

**Other available alloys modifiers:**
- `country_alloys_produces_mult` - percentage increase to alloys production
- `planet_metallurgists_alloys_produces_add` - increase production for metallurgists on planet
- `planet_metallurgists_alloys_produces_mult` - percentage multiplier for metallurgist production
- `country_base_alloys_produces_mult` - percentage multiplier for base production

### Mod File Structure

```
my_alloys/
├── descriptor.mod                              # Mod description
├── common/
│   └── edicts/
│       └── 00_alloys_boost_edicts.txt         # Edict definition
└── localisation/
    ├── english/
    │   └── alloys_boost_l_english.yml         # English localization
    ├── russian/
    │   └── alloys_boost_l_russian.yml         # Russian localization
    └── simp_chinese/
        └── alloys_boost_l_simp_chinese.yml    # Chinese localization
```

### Localization File Requirements

**Important:** All `.yml` files must be encoded in **UTF-8 with BOM** (Byte Order Mark).

Without BOM, localization will not work - the game will display technical names instead of translated text.

### Edict Parameters

**Category:** `campaigns` - edicts in this category:
- Use energy as a resource
- Have infinite duration (`length = -1`)
- Don't require technologies to unlock

**Alternative categories:**
- `edicts` - regular edicts (use unity)
- `unity_ambitions` - unity ambitions

### About Alloys in Stellaris

Alloys are a key strategic resource in Stellaris, used for:
- Building spaceships
- Constructing starbases and their modules
- Upgrading planetary buildings
- Creating megastructures

Base alloys production comes from:
- Metallurgists on planets
- Mining stations with specific modifiers
- Special buildings (e.g., Alloy Foundry)
