# StoppedUI (NexUI) — Documentation

Interface library for Roblox (Luau) featuring a floating window, *Dynamic Island*-style tabs, collapsible sections, themes, keybinds, and various element types (Toggle, Slider, Dropdown, ColorPicker, etc.).

> **Note about the name:** the repository is named *StoppedUIExternal*, while internally the library identifies itself as **NexUI** (see `warn("[NexUI] ...")` and the default window title). They are the exact same thing.

---

## Table of Contents

 1. [Installation](#installation)
 2. [Quick Start](#quick-start)
 3. [Basic Concepts](#basic-concepts)
 4. [Window (`Library.new`)](#window-librarynew)
 5. [Tabs (`new_tab`)](#tabs-new_tab)
 6. [Sections (`new_section`)](#sections-new_section)
 7. [Elements (`section:element`)](#elements-sectionelement)
    * [Common Options](#common-options)
    * [Toggle](#toggle)
    * [Slider](#slider)
    * [Dropdown](#dropdown)
    * [MultiDropdown](#multidropdown)
    * [Button](#button)
    * [TextBox](#textbox)
    * [ColorPicker](#colorpicker)
    * [Label](#label)
    * [Separator](#separator)
 8. [Common Element Methods](#common-element-methods)
 9. [Keybinds](#keybinds)
10. [Element Dependencies](#element-dependencies)
11. [Flags: Reading Values](#flags-reading-values)
12. [Themes](#themes)
13. [Icons](#icons)
14. [Other Functions](#other-functions)
15. [Complete Example](#complete-example)
16. [Known Notes and Pitfalls](#known-notes-and-pitfalls)

---

## Installation

```lua
local Library = loadstring(game:HttpGet(
    "https://raw.githubusercontent.com/Spectro3n/StoppedUIExternal/refs/heads/main/UI.lua"
))()
```

**Requirements**

* An executor supporting `loadstring` and `game:HttpGet`.
* Optional executor functions (`gethui`, `syn.protect_gui`, `getcustomasset`, `writefile`, `isfile`) are used when available. Without them, the UI falls back to `PlayerGui` and icons loaded via URL/local file will not work (Roblox asset IDs continue to work).

---

## Quick Start

```lua
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/Spectro3n/StoppedUIExternal/refs/heads/main/UI.lua"))()

local Window  = Library.new("My UI", Enum.KeyCode.RightShift)
local Tab     = Window:new_tab("Main", "⚙")
local Section = Tab:new_section("General", "Left")

Section:element("Toggle", "Enable", { flag = "enable", default = false }, function(t)
    print("Toggle:", t.Toggle)
end)

Section:element("Slider", "Speed", {
    flag = "speed", min = 0, max = 100, default = 50, suffix = "%",
}, function(t)
    print("Slider:", t.Slider)   -- ⚠ the callback receives a TABLE, not a number
end)
```

---

## Basic Concepts

The hierarchy is always:

```
Library.new()  →  Window
   └─ Window:new_tab()      →  Tab
        └─ Tab:new_section() →  Section
             └─ Section:element()  →  Element
```

Rules that apply to **all** elements:

| Rule | Detail |
| --- | --- |
| **Callbacks always receive a table** | E.g., `{Toggle = true}`, `{Slider = 42}`, `{Dropdown = "A"}`. See the table in [Elements](#elements-sectionelement). |
| **Callbacks run inside `pcall`** | If your callback throws an error, **nothing is displayed**: it fails silently. |
| **Every element has a unique `flag`** | If you omit `flag`, it is generated as `SectionName_ElementName`. |
| **Values are stored in `Library.Flags[flag]`** | E.g., `Library.Flags["speed"].Slider`. |
| **All elements are stored in `Library.Elements[flag]`** | Useful for fetching an element by flag and calling methods on it. |

---

## Window (`Library.new`)

```lua
local Window = Library.new(title, toggleKey)
```

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `string` | `"NexUI"` | Title displayed on the top bar. |
| `toggleKey` | `Enum.KeyCode` | `RightShift` | Keybind that opens/closes the window. |

What the window creates automatically:

* A randomly named `ScreenGui` (`__NexUI_XXXXX`), protected via `syn.protect_gui` / `gethui` when available.
* A blur effect in `Lighting` (`__NexBlur`).
* A draggable top bar featuring the local player's avatar, display name, and current date.
* Bottom **Dynamic Island** with tab buttons (also drags the window).
* Global tooltip, an `Overlay` layer for popups, and a global keybind handler.

Useful properties of the `Window` object: `Window.Title`, `Window.Tabs`, `Window.ActiveTab`, `Window.Open`, `Window.Gui`, `Window.Main`, `Window.ToggleKey`.

---

## Tabs (`new_tab`)

```lua
local Tab = Window:new_tab(name, icon)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | Tab name (appears in the button tooltip). |
| `icon` | `string?` | Emoji/character **or** Roblox image ID. If omitted, uses the first letter of the name in uppercase. |

Accepted formats for `icon` on tabs:

```lua
Window:new_tab("Combat", "⚔")                       -- emoji / text
Window:new_tab("Visuals", "1234567890")             -- numeric ID (becomes rbxassetid://...)
Window:new_tab("Misc", "rbxassetid://1234567890")   -- full asset string
```

The **first created tab** is selected automatically.

In the Dynamic Island, only the active tab is visible; hover over the island to expand and view all tabs.

---

## Sections (`new_section`)

```lua
local Section = Tab:new_section(name, side, options)
```

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `string` | — | Card title (displayed in uppercase). |
| `side` | `"Left"` \| `"Right"` | `"Left"` | Column where the card will be placed. |
| `options` | `table?` | `{}` | `{ collapsed = true }` starts the section collapsed. |

Section methods:

| Method | Description |
| --- | --- |
| `section:element(type, name, options, callback)` | Creates an element. See [Elements](#elements-sectionelement). |
| `section:set_collapsed(bool)` | Collapses/expands the section with an animation. |
| `section:sub_folder(name)` | Creates a collapsible subfolder inside the section. Returns an object with `folder:element(...)`. |

Clicking the card header also collapses/expands the section.

### Subfolders

```lua
local folder = Section:sub_folder("Advanced")
folder:element("Toggle", "Internal Option", { flag = "internal" }, function(t) end)
```

---

## Elements (`section:element`)

```lua
local elem = Section:element(type, name, options, callback)
```

The last two arguments are **flexible** — any of the orders below work:

```lua
Section:element("Toggle", "X", { default = true }, function(t) end)   -- options, callback
Section:element("Toggle", "X", function(t) end, { default = true })   -- callback, options
Section:element("Toggle", "X", function(t) end)                       -- callback only
Section:element("Toggle", "X", { default = true })                    -- options only
```

The method returns the element object (`elem`), which exposes [common methods](#common-element-methods) as well as type-specific methods.

### Summary: What Each Callback Receives

| Type | Callback Payload | Key in `Library.Flags[flag]` |
| --- | --- | --- |
| `Toggle` | `{ Toggle = boolean }` | `.Toggle`, `.Active` |
| `Slider` | `{ Slider = number }` | `.Slider` |
| `Dropdown` | `{ Dropdown = string }` | `.Dropdown` |
| `MultiDropdown` | `{ Selected = { [option] = true } }` | `.Selected` |
| `Button` | `{}` (empty table) | — |
| `TextBox` | `{ Text = string, Enter = boolean }` | `.Text` |
| `ColorPicker` | `{ Color = Color3 }` | `.Color` |
| `Label` / `Separator` | no callback | — |

### Common Options

Apply to all element types (except where noted):

| Option | Type | Description |
| --- | --- | --- |
| `flag` | `string` | Unique identifier. Default: `SectionName_ElementName`. **Always define this whenever possible.** |
| `desc` | `string` | Small description line beneath the title (increases row height by 14 px). |
| `tooltip` | `string` | Text displayed after hovering over the element for \~0.8 s. |

---

### Toggle

```lua
local t = Section:element("Toggle", "Auto Farm", {
    flag    = "autofarm",
    default = false,
    desc    = "Farms automatically",
    tooltip = "Toggles farming on/off",
    locked  = false,
}, function(data)
    print(data.Toggle)
end)
```

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `default` | `boolean` | `false` | Initial state. |
| `locked` | `boolean` | `false` | Locks the toggle **off** with a padlock icon. `set_value` and keybinds are ignored. |

Methods: `set_value(bool)`, `add_keybind(key, mode)` (see [Keybinds](#keybinds)).

> The initial `default = true` state is applied **silently** (the callback does not fire upon creation).

---

### Slider

```lua
Section:element("Slider", "Distance", {
    flag     = "distance",
    min      = 0,
    max      = 500,
    default  = 100,
    decimals = 0,
    step     = 10,
    suffix   = " studs",
    desc     = "Maximum range",
}, function(data)
    local value = data.Slider      -- ✅ use data.Slider
    print(value)
end)
```

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `min` | `number` | `0` | Minimum value. |
| `max` | `number` | `100` | Maximum value. If `max <= min`, it becomes `min + 1`. |
| `default` | `number` | `min` | Initial value (clamped to `[min, max]`). |
| `decimals` | `number` | `0` | Decimal places for both the actual value **and** display. |
| `step` | `number?` | — | Fixed increment (e.g., `5` → 0, 5, 10…). |
| `suffix` | `string` | `""` | Text appended after the value (`"%"`, `" studs"`, etc.). |

Interactions: drag the bar (mouse or touch) or **click the value** to type a number manually. Typed numbers also go through `step`, `decimals`, and `min/max` clamping.

Methods: `set_value(n)`, `set_range(min, max)`.

#### ⚠ Slider: Crucial Construction Details

The slider works properly, but **how you construct it has a catch that trips up many users**. All of these points come directly from the actual code behavior:

**1. The callback receives a table `{ Slider = value }`, not the raw number.**

This is the most important detail. Because every callback in the library runs inside `pcall`, treating the argument as a number **shows no error at all**: the slider moves visually, yet your code does nothing.

```lua
-- ❌ WRONG — the "arithmetic on a table value" error is swallowed by pcall
Section:element("Slider", "Speed", { min = 0, max = 100 }, function(v)
    humanoid.WalkSpeed = v          -- v is a table!
end)

-- ✅ RIGHT
Section:element("Slider", "Speed", { min = 0, max = 100 }, function(data)
    humanoid.WalkSpeed = data.Slider
end)
```

The callback fires **only once** per update (older versions of the library fired twice, once with a number and once with a table; this has been fixed). If you migrated an older script that expected a raw number, simply replace `v` with `data.Slider`.

**2. If using `step` with fractional values, also set `decimals`.**

The value is snapped to `step` first and **then** rounded to `decimals`. With `decimals = 0` (default), a `step = 0.5` ends up rounded back to integers.

```lua
-- ❌ step 0.5 with decimals = 0 → value rounds back to whole numbers
{ min = 0, max = 5, step = 0.5 }

-- ✅ combine step and decimals
{ min = 0, max = 5, step = 0.5, decimals = 1 }
```

**3. Use an explicit and unique `flag`.**

The default flag is `Section_Name`. Two sliders with the same name in the same section (e.g., "Speed" across two subfolders) share the same flag and overwrite each other in `Library.Flags` and `Library.Elements`.

**4. Reading outside the callback:**

```lua
local current = Library.Flags["speed"].Slider
-- or
local current = Library.Elements["speed"]:get_value()
```

**5. Recommended construction pattern:**

```lua
Section:element("Slider", "Speed", {
    flag     = "speed",   -- unique
    min      = 0,
    max      = 100,
    default  = 16,
    decimals = 0,
    step     = 1,
    suffix   = "",
}, function(data)
    local value = data.Slider  -- always access via .Slider
    -- your logic here
end)
```

---

### Dropdown

```lua
Section:element("Dropdown", "Target", {
    flag    = "target",
    options = { "Head", "Torso", "Legs" },
    default = "Torso",
}, function(data)
    print(data.Dropdown)
end)
```

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `options` | `{string}` | `{"Option"}` | List of options. |
| `default` | `string` | `options[1]` | Initial option. |

When there are **more than 7 options**, the dropdown menu automatically includes a search bar.

Methods: `set_value(str)`, `set_options(newOptions, keepValue)`. `keepValue = true` preserves the current value if it still exists in the new list; otherwise, it selects the first option.

---

### MultiDropdown

```lua
Section:element("MultiDropdown", "Parts", {
    flag    = "parts",
    options = { "Head", "Torso", "Arms", "Legs" },
    default = { "Head", "Torso" },   -- ← array
}, function(data)
    for option, active in pairs(data.Selected) do
        print(option, active)
    end
end)
```

* `default` is an **array** of strings.
* The value (`data.Selected` / `Library.Flags[flag].Selected`) is a **dictionary** `{ [option] = true }`. Unselected options **do not appear** in the table.
* The displayed text shows the names (up to 2), `N selected` (3+), or `None`.

```lua
if Library.Flags["parts"].Selected["Head"] then ... end
```

Methods: `set_value(dict)`, `set_options(newOptions, keepSelection)`.

---

### Button

```lua
Section:element("Button", "Reset", { desc = "Resets everything to default" }, function()
    print("clicked")
end)
```

Methods: `set_text(str)`.

---

### TextBox

```lua
Section:element("TextBox", "Name", {
    flag        = "name",
    default     = "",
    placeholder = "Type here...",
}, function(data)
    print(data.Text, data.Enter)   -- Enter = true if submitted by pressing Enter
end)
```

The callback fires when the box **loses focus**. `Library.Flags[flag].Text` updates in real time on every character typed.

Methods: `set_value(str)` — updates the text and flag without firing the callback.

---

### ColorPicker

```lua
Section:element("ColorPicker", "ESP Color", {
    flag    = "esp_color",
    default = Color3.fromRGB(255, 0, 0),
}, function(data)
    print(data.Color)
end)
```

Click the color swatch to open the picker (SV square, hue bar, preview, and HEX field). The popup opens to the left of the swatch and shifts to the right if there isn't enough screen space.

Methods: `set_value(Color3)`.

---

### Label

```lua
local lbl = Section:element("Label", "Informational text with automatic line wrapping.")
lbl:set_text("New text")
```

---

### Separator

```lua
Section:element("Separator", "")          -- plain line
Section:element("Separator", "Advanced")  -- line with centered title
```

---

## Common Element Methods

Available on **all** elements returned by `section:element`:

| Method | Description |
| --- | --- |
| `elem:set_visible(bool)` | Shows/hides the element row. |
| `elem:get_value()` | Returns the current value (`boolean`, `number`, `string`, `table`, or `Color3`, depending on element type). |
| `elem:set_value(v)` | Sets the value **and triggers the callback** (does not exist on Button/Label/Separator). |
| `elem:depends_on(flag, fn)` | See [Element Dependencies](#element-dependencies). Returns the element itself. |
| `elem:set_callback(fn)` | See the [note in Known Pitfalls](#known-notes-and-pitfalls). |

Element properties: `elem.Type`, `elem.Name`, `elem.Flag`.

### Modified Indicator (Dirty Dot)

Toggle, Slider, Dropdown, MultiDropdown, and ColorPicker display a small yellow dot on the left edge whenever the current value **differs from its default** (`default`). It disappears when the value returns to default.

---

## Keybinds

Only **Toggle** elements support keybinds.

```lua
local t = Section:element("Toggle", "Fly", { flag = "fly" }, function(d) end)
t:add_keybind(Enum.KeyCode.F, "Toggle")   -- default key and mode
```

Calling `add_keybind` adds a gear icon next to the toggle. Clicking it opens a popup allowing the user to:

* Change the key (click → press a new key) or clear it with **Clear**.
* Select the activation mode.

| Mode | Behavior |
| --- | --- |
| `"Toggle"` | Each press alternates between on and off. |
| `"Hold"` | Active only while the key is held down. |
| `"Always"` | Pressing turns the toggle on and keeps it on. |

Keybinds **do not trigger** if the game is capturing input (e.g., typing in chat — `gameProcessedEvent`). The window toggle key set in `Library.new(…, toggleKey)` is handled before this check.

When the user changes the key/mode via the popup, the updated values are stored in `Library.Flags[flag].Keybind` and `Library.Flags[flag].Mode`.

### On-Screen Keybind List

```lua
Library.KeybindList(Window, true)    -- show (draggable by its title)
Library.KeybindList(Window, false)   -- hide
```

Alternatively, using method syntax: `Window:KeybindList(true)`. It refreshes every 0.5 s and lists only **enabled** toggles that have a keybind, formatted as `[KEY M]` (`T` = Toggle, `H` = Hold, `A` = Always).

---

## Element Dependencies

Shows or hides an element based on the value of another element.

```lua
Section:element("Toggle", "Use FOV", { flag = "use_fov" }, function() end)

Section:element("Slider", "FOV Size", { flag = "fov_size", min = 10, max = 400, default = 100 }, function() end)
    :depends_on("use_fov", function(flags)
        return flags.Toggle        -- flags = Library.Flags["use_fov"]
    end)
```

* `fn` receives the `Library.Flags[targetFlag]` table and must return `true` (visible) or `false` (hidden).
* The condition is evaluated upon creation and **every time** the target element changes.
* Each element can depend on **one** target at a time (registered per dependent `flag`).

---

## Flags: Reading Values

```lua
-- Via the Flags table
local on   = Library.Flags["autofarm"].Toggle
local spd  = Library.Flags["speed"].Slider
local tgt  = Library.Flags["target"].Dropdown
local col  = Library.Flags["esp_color"].Color
local txt  = Library.Flags["name"].Text
local sel  = Library.Flags["parts"].Selected

-- Via the Elements table
local el = Library.Elements["speed"]
print(el:get_value())
el:set_value(80)
```

Useful for reading settings inside loops (`RunService`) without relying on callbacks.

---

## Themes

```lua
Library:SetTheme("Ocean")
```

Available themes: `Default`, `Stopped`, `Midnight`, `Ocean`, `Rose`, `Sunset`, `Mono`.

* Theme switching is animated (0.4 s tween) and updates all existing elements.
* Passing an invalid theme name prints a `warn` and changes nothing.
* `Library.CurrentTheme` stores the active theme name.
* `Library.Themes` contains the color palettes. To create a custom theme, add a table containing **all** keys from `Library.Themes.Default`:

```lua
Library.Themes.Custom = {
    BG = Color3.fromRGB(10,10,10), IconBar = ..., Panel = ..., Elevated = ..., Hover = ..., Active = ...,
    Card = ..., CardHead = ..., Accent = ..., AccentDim = ..., AccentGlow = ...,
    Text = ..., TextSub = ..., TextMut = ..., TextDis = ...,
    Border = ..., BorderLight = ..., Success = ..., Warning = ..., Danger = ...,
    ToggleBg = ..., ToggleKnob = ..., SliderTrack = ..., SliderFill = ..., SliderKnob = ...,
}
Library:SetTheme("Custom")
```

---

## Icons

`Library.Icons` contains the built-in icons used internally:

| Key | Usage |
| --- | --- |
| `Lock` | Padlock icon on `locked` toggles. |
| `Arrow` | Arrows on sections, subfolders, and dropdowns. |
| `Gear` | Keybind settings gear icon. |

The internal icon renderer accepts: emoji/text, numeric ID, `rbxassetid://…`, `rbxasset://…`, local `.png/.jpg` file, and `http(s)` URL (downloaded and cached via `writefile` when supported by the executor).

---

## Other Functions

### `Library:Dialog(title, message, onConfirm, onCancel)`

Opens a modal dialog with **Confirm** and **Cancel** buttons.

```lua
Library:Dialog("Reset", "Do you want to restore default settings?",
    function() print("confirmed") end,
    function() print("canceled") end
)
```

> This function **yields** until the opening animation finishes (\~0.35 s) before continuing. If calling it inside a callback and you don't want to block execution, wrap it in `task.spawn`.

### `Window:SelectTab(tab)`

Programmatically selects a tab.

### `Window:UpdateIslandState()`

Reapplies the visual state of the tab island (you normally do not need to call this).

### `Library:Watermark(...)`

Exists solely for backwards compatibility; **does nothing** (feature removed).

---

## Complete Example

```lua
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/Spectro3n/StoppedUIExternal/refs/heads/main/UI.lua"))()

Library:SetTheme("Stopped")
local Window = Library.new("Stopped Hub", Enum.KeyCode.RightShift)

-- ═════════ TAB: COMBAT ═════════
local Combat = Window:new_tab("Combat", "⚔")

local Aim = Combat:new_section("Aimbot", "Left")

Aim:element("Toggle", "Enable", {
    flag = "aim_on", default = false, desc = "Enables aim assist",
}, function(d)
    print("Aimbot:", d.Toggle)
end):add_keybind(Enum.KeyCode.E, "Hold")

Aim:element("Slider", "Smoothness", {
    flag = "aim_smooth", min = 0, max = 1, default = 0.25, decimals = 2, step = 0.05,
}, function(d)
    print("Smoothness:", d.Slider)
end):depends_on("aim_on", function(f) return f.Toggle end)

Aim:element("Dropdown", "Target", {
    flag = "aim_target", options = { "Head", "Torso", "Legs" }, default = "Head",
}, function(d)
    print("Target:", d.Dropdown)
end)

Aim:element("MultiDropdown", "Ignore", {
    flag = "aim_ignore", options = { "Friends", "Team", "NPCs" }, default = { "Friends" },
}, function(d)
    print("Ignoring friends?", d.Selected["Friends"] == true)
end)

local Fov = Combat:new_section("FOV", "Right")

Fov:element("ColorPicker", "Circle Color", {
    flag = "fov_color", default = Color3.fromRGB(45, 125, 255),
}, function(d)
    print("Color:", d.Color)
end)

local adv = Fov:sub_folder("Advanced")
adv:element("TextBox", "Prefix", { flag = "prefix", placeholder = "e.g. !" }, function(d)
    print("Prefix:", d.Text)
end)

-- ═════════ TAB: SETTINGS ═════════
local Settings = Window:new_tab("Settings", "🛠")
local UI = Settings:new_section("Interface", "Left")

UI:element("Dropdown", "Theme", {
    flag = "ui_theme",
    options = { "Default", "Stopped", "Midnight", "Ocean", "Rose", "Sunset", "Mono" },
    default = "Stopped",
}, function(d)
    Library:SetTheme(d.Dropdown)
end)

UI:element("Toggle", "Keybind List", { flag = "kb_list" }, function(d)
    Window:KeybindList(d.Toggle)
end)

UI:element("Button", "Reset All", function()
    task.spawn(function()
        Library:Dialog("Reset", "Are you sure?", function() print("reset") end)
    end)
end)

-- Reading values inside a loop
game:GetService("RunService").Heartbeat:Connect(function()
    if Library.Flags["aim_on"].Toggle then
        local target = Library.Flags["aim_target"].Dropdown
        local smooth = Library.Flags["aim_smooth"].Slider
        -- ...
    end
end)
```

---

## Known Notes and Pitfalls

| Situation | Explanation |
| --- | --- |
| **Callback "does nothing" with no error** | All callbacks run inside `pcall`. Any error inside them fails silently. To debug, wrap the body in `local ok, err = pcall(function() ... end); if not ok then warn(err) end` or add a `print` at the start. |
| **Treated the argument as a number** | The Slider callback (and all others) receives a table. Use `data.Slider`, `data.Toggle`, etc. |
| **`elem:set_callback(fn)` doesn't change behavior** | It only sets `elem._callback`, whereas elements invoke the callback passed upon creation. To swap logic dynamically, use an intermediary function that checks your own variable. |
| **`set_value` triggers the callback** | There is no public method to update silently; the internal function `elem._setValue(value, true)` (second argument = silent) exists on Toggle, Dropdown, MultiDropdown, and ColorPicker, though it is a private API and subject to change. |
| **Duplicate flags** | Two elements sharing the same `flag` (or same name + section without a `flag`) overwrite each other in `Library.Flags` and `Library.Elements`. Always specify a unique `flag`. |
| **Multiple windows** | `Library.Overlay` is global and gets overwritten by the most recently created window; popups and dialogs use this reference. Stick to **one window per execution**. |
| **Applying themes before/after** | `SetTheme` works both before and after creating the window; existing elements update with an animation. |
| **Executor without `getcustomasset`** | Icons via URL/local file will not load. Use Roblox asset IDs (`rbxassetid://`). |
| **`locked = true`** | The toggle remains permanently off and ignores `set_value` and keybinds. |
| **Tooltip** | Only appears after hovering still for \~0.8 s and disappears as soon as the cursor leaves the element. |

---

*Documentation based directly on reading `UI.lua`.*
