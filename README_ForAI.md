# WarStrat_web — менеджер стратагем Warhammer 40,000 (10-я редакция)

Веб-приложение для настольного Warhammer 40,000 10th edition: помогает быстро находить стратагемы выбранного детачмента, фильтровать их по фазам и следить за командными очками (CP) прямо во время игры.

Проект полностью статический — HTML, CSS и vanilla JavaScript без сборки, фреймворков и зависимостей. Все игровые данные хранятся в JSON, поэтому контент можно править, не трогая код.

**Живая версия:** <https://canuphilmahar.github.io/WarStrat_web/>

## Возможности

- Выбор фракции и детачмента. Одновременно можно выбрать только один детачмент.
- 11 базовых стратагем 10-й редакции + 6 стратагем выбранного детачмента — всего 17 на выбор.
- Разделение на «Ваш ход» и «Ход противника», внутри — фазы: командование, движение, стрельба, заряд, бой.
- Стратагемы с фазой «любая» (`always`) показываются в каждой фазе, стратагемы «любой ход» (`who: "a"`) — в обеих категориях.
- Фазовые группы при загрузке свёрнуты; заголовки категорий и фаз кликабельны.
- Счётчик CP: `+1` и `−1` за нажатие, режим `+2 CP`, сброс. Кнопка «Использовать» блокируется, если CP не хватает.
- Счётчик VP с кнопкой `+1 VP`.
- Главная способность выбранной фракции: Waaagh! у орков и Oath of Moment у Кровавых Ангелов.
- CP, VP, выбранная фракция и детачмент сохраняются в `localStorage` и восстанавливаются после перезагрузки.
- Глоссарий на 92 термина: поиск, карточка термина и автоматические ссылки из описаний стратагем.
- Локализация EN/RU с переключателем. Выбранный язык запоминается в `localStorage` (`warstrat_lang`), при первом входе берётся из языка браузера.
- Тёмная тема и адаптивная вёрстка для телефона.
- Загрузка JSON с обходом кэша (`?v=<timestamp>` + `cache: "no-store"`), чтобы правки данных появлялись сразу после обновления страницы.

## Быстрый старт

Приложению нужен любой статический HTTP-сервер: `fetch()` не работает при открытии `index.html` напрямую через `file://`.

```bash
git clone https://github.com/CanUPhilMahar/WarStrat_web.git
cd WarStrat_web
python -m http.server 8000
```

Откройте <http://localhost:8000>.

Подойдёт и любой другой вариант: `npx serve`, расширение Live Server в VS Code и т. п.

## Структура проекта

```text
WarStrat_web/
├── index.html              # разметка интерфейса
├── style.css               # тёмная тема, адаптивная вёрстка
├── script.js               # загрузка данных, рендер, CP, глоссарий, язык
├── i18n.js                 # строки интерфейса EN/RU
├── core/                   # английские базовые данные
│   ├── list.json           # фракции и их главные способности
│   ├── core.json           # базовые стратагемы 10-й редакции
│   └── glossary.json       # термины глоссария (EN + RU)
├── core_ru/                # те же файлы на русском
├── factions/               # детачменты фракций (EN)
├── factions_ru/            # детачменты фракций (RU)
├── assets/                 # по 6 стратагем на детачмент (EN)
├── assets_ru/              # по 6 стратагем на детачмент (RU)
└── ...
```

## Как это работает

1. При загрузке `script.js` выбирает папку по языку: `core/` для EN или `core_ru/` для RU, и запрашивает `list.json`, `core.json` и `glossary.json`.
2. При выборе фракции загружается `factions/<faction_id>.json` (`factions_ru/` для RU) и строится список детачментов.
3. При выборе детачмента загружается `assets/<detachment_id>.json` (`assets_ru/` для RU); к 11 базовым стратагемам добавляются 6 детачментных.
4. `render()` раскладывает стратагемы по категориям «Ваш ход» / «Ход противника» и по фазам. Все фазовые группы создаются свёрнутыми.
5. CP, VP, выбранная фракция и детачмент сохраняются в `localStorage`. Бэкенда нет — всё работает в браузере.

## Контент

Проект рассчитан на **10-ю редакцию**. В нём нет выбора размера игры, Detachment Points и контента 11-й редакции.

| Фракция | Детачментов | Стратагем на детачмент |
| --- | ---: | ---: |
| Blood Angels | 18 | 6 |
| Orks | 11 | 6 |

Базовый набор — 11 стратагем: Command Re-roll, Counter-offensive, Epic Challenge, Insane Bravery, Grenade, Tank Shock, Rapid Ingress, Fire Overwatch, Go to Ground, Smokescreen, Heroic Intervention.

<details>
<summary>Все детачменты Blood Angels</summary>

1st Company Task Force, Angelic Inheritors, Anvil Siege Force, Armoured Speartip, Bastion Task Force, Ceramite Sentinels, Firestorm Assault Force, Gladius Task Force, Headhunter Task Force, Ironstorm Spearhead, Liberator Assault Group, Librarius Conclave, Orbital Assault Force, Rage-cursed Onslaught, Stormlance Task Force, The Angelic Host, The Lost Brethren, Vanguard Spearhead.

</details>

<details>
<summary>Все детачменты Orks</summary>

War Horde, Da Big Hunt, Kult of Speed, Dread Mob, Green Tide, Bully Boyz, Taktikal Brigade, More Dakka!, Freebooter Krew, Speedwaaagh!, Blitz Brigade.

</details>

## Формат данных

### Фракции — `core/list.json`

```json
[
  {
    "id": "blood_angels",
    "name": "Blood Angels",
    "ability": {
      "name": "Oath of Moment",
      "description": "At the start of your Command phase, if you have not selected an Oath of Moment target, select one enemy unit..."
    }
  },
  {
    "id": "orks",
    "name": "Orks",
    "ability": {
      "name": "Waaagh!",
      "description": "Once per battle, at the start of your Command phase, you can call a Waaagh!..."
    }
  }
]
```

`id` используется в именах файлов: `factions/<id>.json` и `assets/<detachment_id>.json`. Поле `ability` — главная способность фракции; она показывается отдельной панелью после выбора фракции.

### Детачменты — `factions/<faction_id>.json`

```json
[
  {
    "id": "gladius_task_force",
    "name": "Gladius Task Force",
    "description": "Combat Doctrines: At the start of your Command phase, select Devastator, Tactical or Assault..."
  }
]
```

### Стратагемы — `core/core.json` и `assets/<detachment_id>.json`

Оба файла используют один и тот же формат — массив стратагем:

```json
[
  {
    "name": "Armour of Contempt",
    "cost": 1,
    "whe": "always",
    "who": "a",
    "description": "When your opponent's Shooting phase or the Fight phase, just after an enemy unit has selected its targets..."
  }
]
```

| Поле | Тип | Описание |
| --- | --- | --- |
| `name` | string | Название стратагемы (в `_ru`-файлах — уже переведённое). |
| `cost` | number | Стоимость в CP. |
| `whe` | string | Фаза: `always`, `command`, `movement`, `shooting`, `charge`, `fight`. |
| `who` | string | Чей ход: `y` — ваш, `e` — противника, `a` — любой. |
| `description` | string | Текст правила. |

Стратагемы с `whe: "always"` дублируются в каждой фазе, а с `who: "a"` — в обеих категориях хода. Поэтому количество карточек на экране больше, чем число стратагем в футере.

### Русские данные — папки `*_ru`

Русские файлы повторяют структуру английских, но с переведёнными текстовыми полями:

- `core_ru/list.json` — названия фракций и их способностей;
- `core_ru/core.json` — базовые стратагемы;
- `factions_ru/<faction_id>.json` — детачменты;
- `assets_ru/<detachment_id>.json` — стратагемы детачментов;
- `core_ru/glossary.json` — глоссарий (поля `term`, `aliases`, `definition` уже на русском).

При переключении языка приложение загружает данные из соответствующей папки, поэтому переводить нужно только `name` и `description` (стоимость и фазы остаются прежними).

### Глоссарий — `core/glossary.json` и `core_ru/glossary.json`

Английский файл хранит оба языка, а русский — только русские поля:

```json
[
  {
    "id": "cp",
    "term": "CP (Command Points)",
    "term_ru": "CP (очки командования)",
    "aliases": ["CP", "Command Points"],
    "aliases_ru": ["CP", "ОЧ", "очки командования"],
    "definition": "Command Points are the resource spent to use Stratagems...",
    "definition_ru": "Очки командования — ресурс, который тратится на использование стратагем...",
    "autoLink": false
  }
]
```

В `core_ru/glossary.json` используются поля `term`, `aliases` и `definition` с русским текстом. Если `autoLink: true`, термин автоматически подсвечивается в описаниях стратагем и детачментов и открывает карточку глоссария по клику.

## Как добавить контент

### Новый детачмент

1. Создайте `assets/<detachment_id>.json` с 6 стратагемами и его перевод `assets_ru/<detachment_id>.json`.
2. Добавьте объект `{ id, name, description }` в `factions/<faction_id>.json` и переведённый — в `factions_ru/<faction_id>.json`.
3. Проверьте JSON и обновите страницу.

### Новая фракция

1. Добавьте `{ id, name, ability }` в `core/list.json` и переведённый вариант в `core_ru/list.json`.
2. Создайте `factions/<faction_id>.json` и `factions_ru/<faction_id>.json`.
3. Создайте файлы детачментов в `assets/` и `assets_ru/`.

### Новая базовая стратагема

Добавьте её в `core/core.json` и в `core_ru/core.json`.

## Проверка изменений

```bash
# синтаксис JavaScript
node --check script.js
node --check i18n.js

# валидность JSON
node -e "const fs=require('fs');for(const d of ['core','core_ru','factions','factions_ru','assets','assets_ru'])for(const f of fs.readdirSync(d))if(f.endsWith('.json'))JSON.parse(fs.readFileSync(d+'/'+f,'utf8'));console.log('JSON OK')"
```

После изменений откройте сайт и проверьте: выбор фракции и способность, список детачментов, загрузку стратагем, переключение EN/RU, счётчики CP/VP и восстановление состояния после перезагрузки.

## Деплой

Сайт публикуется через **GitHub Pages** из ветки `main` (корень репозитория). Сборка не нужна: достаточно запушить изменения.

## Дисклеймер

Неофициальный фанатский проект. Warhammer 40,000 и связанные названия, правила и термины принадлежат Games Workshop. Проект не связан с Games Workshop и не предназначен для коммерческого использования.
