Гайд для создания lua скриптов под систему Scripts в Anxium

## Как это работает

1. Положи файл .lua в папку AnxiumHub/scripts (создаётся при первом запуске Anxium)
2. В меню Anxium открой вкладку Scripts
3. Нажми Refresh чтобы обновить список локальных файлов
4. Нажми Start у нужного скрипта
5. Скрипт вызывает Anxium.RegisterScript
6. Stop останавливает скрипт и вызывает onUnload

По умолчанию RegisterScript создаёт отдельную вкладку слева
Можно встроить карточки в уже существующие разделы: Visuals, Combat, Movement, Settings

Настройки запущенных скриптов сохраняются в конфиг Anxium (.cfg)
Файлы скриптов всегда лежат только в AnxiumHub/scripts

## Конфиг и скрипты

Если при Save ни один скрипт не запущен:
- в cfg нет данных о скриптах

Если один или несколько скриптов запущены, в cfg сохраняется:
- имя файла скрипта
- author (если указан)
- autoStart
- настройки UI (тумблеры, слайдеры, списки, бинды)

При Load конфига Anxium ищет файлы в AnxiumHub/scripts по имени
Если файла нет, скрипт не запустится (нужно положить lua вручную)

## Минимальный пример (своя вкладка)

```lua
local Anxium = (getgenv and getgenv().Anxium) or shared.Anxium
if not Anxium or type(Anxium.RegisterScript) ~= "function" then
    return warn("[script] Start only from Anxium -> Scripts")
end

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LP = Players.LocalPlayer

local conn

Anxium.RegisterScript({
    id = "example_speed",
    name = "Example Speed",
    author = "YourName",
    icon = "rbxassetid://113164012451432",

    buildUI = function(parent, UI, API)
        local card = UI.Section("Main")

        local _, getEnabled, setEnabled = UI.Toggle(card, "Enabled", false, function(on)
        end)

        UI.Slider(card, "Speed", 16, 100, 32, function(v)
        end)

        API.RegisterBind("Example Speed Enabled", getEnabled, setEnabled)

        UI.Button(card, "Ping", function()
            API.Notify("Example Speed", "pong")
        end)
    end,

    onLoad = function(API)
        local cfg = API.GetConfig()
        conn = RunService.Heartbeat:Connect(function()
            if cfg.tog_Enabled ~= true then return end
            local char = LP.Character
            local hum = char and char:FindFirstChildOfClass("Humanoid")
            if hum then
                hum.WalkSpeed = tonumber(cfg.sld_Speed) or 32
            end
        end)
    end,

    onUnload = function()
        if conn then
            conn:Disconnect()
            conn = nil
        end
        local char = LP.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.WalkSpeed = 16
        end
    end,
})
```

## Карточки в готовых разделах (Combat / Movement / Visuals)

Чтобы не создавать отдельную вкладку, укажи поле tab

Доступные значения:
- Visuals (aliases: visual, esp)
- Combat (aliases: aim)
- Movement (aliases: move, misc)
- Settings
- Configs
- Scripts

Пример: карточка в Combat

```lua
local Anxium = (getgenv and getgenv().Anxium) or shared.Anxium
if not Anxium or type(Anxium.RegisterScript) ~= "function" then
    return warn("[script] Start only from Anxium -> Scripts")
end

Anxium.RegisterScript({
    id = "combat_helper",
    name = "Combat Helper",
    author = "YourName",
    tab = "Combat",

    buildUI = function(parent, UI, API)
        local card = UI.Card("Combat Helper", "left")

        local _, getOn, setOn = UI.Toggle(card, "Enabled", false, function(on)
        end)

        UI.Slider(card, "Strength", 1, 100, 50, function(v)
        end)

        API.RegisterBind("Combat Helper", getOn, setOn)
    end,

    onLoad = function(API)
        local cfg = API.GetConfig()
    end,

    onUnload = function()
    end,
})
```

Пример: две карточки слева и справа в Movement

```lua
Anxium.RegisterScript({
    id = "move_pack",
    name = "Move Pack",
    author = "YourName",
    tab = "Movement",

    buildUI = function(parent, UI, API)
        local a = UI.Section("Custom Speed", "left")
        UI.Toggle(a, "Enabled", false, function() end)
        UI.Slider(a, "Speed", 16, 80, 28, function() end)

        local b = UI.Section("Custom Jump", "right")
        UI.Toggle(b, "Enabled", false, function() end)
        UI.Slider(b, "Power", 50, 200, 90, function() end)
    end,

    onLoad = function(API) end,
    onUnload = function() end,
})
```

При Stop удаляются только карточки этого скрипта
Встроенный раздел (Combat / Movement и т.д.) не ломается

Если tab указан неверно или раздел не найден, создаётся обычная отдельная вкладка

## Позиция карточки: left / right

Во вкладках Visuals, Combat и Movement карточки идут в 2 колонки

Второй аргумент у Section / Card задаёт сторону:

```lua
UI.Section("My Card", "left")
UI.Card("My Card", "right")
```

Допустимые значения:
- left / l / 1
- right / r / 2

Если сторону не указать, карточка встанет автоматически (по очереди left/right)

Для своей отдельной вкладки (без tab) колонок нет, параметр стороны можно не писать

## RegisterScript

```lua
Anxium.RegisterScript({
    id = "unique_id",
    name = "Display Name",
    author = "nick",
    icon = "rbxassetid://...",
    tab = "Combat",

    buildUI = function(parent, UI, API)
    end,

    onLoad = function(API)
    end,

    onUnload = function()
    end,
})
```

Поля:
- id - обязательный уникальный id
- name - имя вкладки (если tab не задан) и отображаемое имя
- author - автор в списке Scripts
- icon - иконка вкладки (только если создаётся своя вкладка)
- tab - опционально: раздел Anxium для карточек
- buildUI - UI скрипта
- onLoad / onUnload - логика

## UI

UI.Section(title, side) или UI.Card(title, side)
Создаёт карточку. side опционально: left или right
Возвращает parent для Toggle / Slider / Dropdown / Button / Label

UI.Toggle(parent, name, default, callback)
Ключ в cfg: tog_Имя

UI.Slider(parent, name, min, max, default, callback)
Ключ в cfg: sld_Имя

UI.Dropdown(parent, name, options, default, callback)
Ключ в cfg: dd_Имя
options - таблица строк

UI.Button(parent, name, callback)
Кнопка без сохранения состояния

UI.Label(parent, text)
Текстовая подсказка

Значения Toggle, Slider и Dropdown лежат в Config.Scripts[id] и сохраняются в .cfg только пока скрипт запущен

## API

- API.Id
- API.TabName
- API.Tab
- API.OwnsTab - true если создана своя вкладка, false если встроены карточки
- API.TargetTab - имя раздела при встраивании
- API.UI
- API.Theme
- API.Notify(title, text)
- API.GetConfig()
- API.SetConfig(table)
- API.RegisterBind(displayName, getState, setState)

RegisterBind добавляет бинд в Settings Anxium. get и set обычно берутся из UI.Toggle

## Author

```lua
author = "co4vm",
```

В списке Scripts:

upload date: 01.11.2026 12:30:00  |  author: co4vm

Подпись author: серым, ник цветом темы. Автор читается из файла ещё до Start

## Иконки

Любой rbxassetid://...
Каталог: https://www.icons.rest/

```lua
icon = "rbxassetid://113164012451432",
```

Иконка нужна для своей вкладки. При tab = "Combat" и т.п. новая вкладка не создаётся

## onLoad и onUnload

В onLoad:
- возьми cfg = API.GetConfig()
- применяй tog_ / sld_ / dd_
- создавай connections, ESP, hooks

В onUnload:
- Disconnect всех connections
- Destroy GUI и instances
- верни изменённые свойства персонажа или игры

Без onUnload после Stop логика может продолжать работать
Карточки UI при Stop Anxium убирает сам

## Файлы

AnxiumHub/scripts - твои .lua файлы
AnxiumHub/configs - конфиги .cfg

Положи скрипт в AnxiumHub/scripts, в меню Scripts нажми Refresh, затем Start

## Важно

- Скрипт должен вызывать Anxium.RegisterScript
- Запускай только через Scripts -> Start
- id должен быть уникальным. Если такой уже запущен, сначала Stop
- tab встраивает карточки в готовый раздел
- side у Section/Card ставит карточку слева или справа
- В onUnload чисти connections и instances

## Чеклист

1. Проверка getgenv().Anxium и RegisterScript
2. Уникальный id
3. author (желательно)
4. tab = "Combat" / "Movement" / "Visuals" если нужны карточки в разделе
5. UI.Section("Name", "left") или "right" для позиции
6. buildUI с Section/Card и Toggle/Slider
7. RegisterBind для важных тумблеров
8. onLoad читает cfg
9. onUnload чистит всё
10. Файл лежит в AnxiumHub/scripts
11. Scripts -> Refresh -> Start
