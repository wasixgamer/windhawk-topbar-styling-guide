# The Windhawk TopBar Styling Guide

## Support the Creator

If you enjoy this mod and want to support its development, consider becoming a patron:

[![Patreon](https://img.shields.io/badge/Support%20on-Patreon-orange)](https://www.patreon.com/WasiXGamer/join)

Your support helps me continue improving the TopBar and adding new features. Thank you!

This guide provides a collection of styling customizations for the **TopBar for Windhawk** mod, a feature-rich top taskbar hosted by a dedicated Explorer tool process.

If you're not familiar with Windhawk, here are the steps for installing the mod:

- Download Windhawk from [windhawk.net](https://windhawk.net/) and install it.
- Go to "Mods" in the upper right menu.
- Find and install the **TopBar for Windhawk** mod.

After installing the mod, open its Settings tab and adjust the styles according to your preferences.

## Table of contents

* [Themes](#themes)
* [Introduction](#introduction)
  * [Supported components](#supported-components)
  * [Finding targets](#finding-targets)
* [Style syntax](#style-syntax)
  * [Target syntax](#target-syntax)
  * [Value syntax](#value-syntax)
  * [Style constants](#style-constants)
  * [Theme modes & @Dark / @Light](#theme-modes--dark--light)
  * [Resource variables](#resource-variables)
* [General](#general)
  * [Bar Stylings](#bar-stylings)
* [Task list](#task-list)
  * [Task button Stylings](#task-button-stylings)
* [Control center](#control-center)
  * [Status buttons](#status-buttons)
  * [Control Center Tiles](#control-center-tiles)
  * [Flyout panels](#flyout-panels)
  * [Toggle switches](#toggle-switches)
* [Start menu](#start-menu)
* [Search](#search)
* [Media Player](#media-player)
* [Weather](#weather)
* [Recycle bin](#recycle-bin)
* [Resource monitor](#resource-monitor)
* [System Tray](#system-tray)
* [Notifications](#notifications)
* [Colors](#colors)

## Themes

Themes are collections of styles that can be selected from the **Theme** dropdown in the mod settings. Following is the list of themes available:

| Theme | Preview |
|-------|---------|
| [GreenBar](https://github.com/wasixgamer/windhawk-topbar-styling-guide/tree/main/Themes/GreenBar) | [![GreenBar](https://raw.githubusercontent.com/wasixgamer/windhawk-topbar-styling-guide/HEAD/Themes/GreenBar/screenshot.png)](https://github.com/wasixgamer/windhawk-topbar-styling-guide/tree/main/Themes/GreenBar) |
| [NoIslands](https://github.com/wasixgamer/windhawk-topbar-styling-guide/tree/main/Themes/NoIslands) | [![NoIslands](https://raw.githubusercontent.com/wasixgamer/windhawk-topbar-styling-guide/HEAD/Themes/NoIslands/screenshot.png)](https://github.com/wasixgamer/windhawk-topbar-styling-guide/tree/main/Themes/NoIslands) |
| [OS27 GoldenGate](https://github.com/wasixgamer/windhawk-topbar-styling-guide/tree/main/Themes/OS27%20GoldenGate) | [![OS27 GoldenGate](https://raw.githubusercontent.com/wasixgamer/windhawk-topbar-styling-guide/dec72b4c5382da44b83c63b74f195fc4353493c6/Themes/OS27%20GoldenGate/screenshot.png)](https://github.com/wasixgamer/windhawk-topbar-styling-guide/tree/main/Themes/OS27%20GoldenGate) |
| [Midnight Neon](https://github.com/wasixgamer/windhawk-topbar-styling-guide/tree/main/Themes/Midnight%20Neon) | [![Midnight Neon](https://raw.githubusercontent.com/wasixgamer/windhawk-topbar-styling-guide/main/Themes/Midnight%20Neon/screenshot.png)](https://github.com/wasixgamer/windhawk-topbar-styling-guide/tree/main/Themes/Midnight%20Neon) |
| [Neon Blue](https://github.com/wasixgamer/windhawk-topbar-styling-guide/tree/main/Themes/Neon%20Blue) | [![Neon Blue](https://raw.githubusercontent.com/wasixgamer/windhawk-topbar-styling-guide/HEAD/Themes/Neon%20Blue/screenshot.png)](https://github.com/wasixgamer/windhawk-topbar-styling-guide/tree/main/Themes/Neon%20Blue) |

The **Theme** dropdown also includes **Neon Blue (Island)**, a floating-pill variant of Neon Blue (`Width=Auto`).

More themes can be contributed to the mod. Contributions are welcome.


## Introduction

The TopBar mod adds a second, fully independent taskbar docked to the top of the screen. It features:

- **Task list** — window icons, titles, click-to-activate, double-click maximize, per-window right-click menu. Can be swapped for a single **Application name** button showing the current foreground app.
- **Control centre** — Display (brightness, per-monitor sliders, Dark Mode, Night light), Sound (volume, per-app mixer, output device picker, mute), Wi-Fi (scan / connect / disconnect / password entry), Bluetooth (scan, pair, connect, battery level), Battery (percentage, health), Weather (current conditions, hourly forecast, location search), Recycle Bin (size, item count, empty with confirm), Resource Monitor (CPU / RAM / GPU tabs with live graph, GPU selector), and Media Player (album art, transport controls, live progress bar, audio-reactive visualizer).
- **Start menu replacement** — custom Start menu with account and power panels, a searchable app catalog, pinned apps, optional folders, and alignment controls. It can be assigned to the Start key and taskbar Start button.
- **Search replacement** — Spotlight-style search across apps (including executable names), files, Windows Settings pages, subpages, and Control Panel items. Supported settings can expose quick toggles or a power-plan picker in results. It can be assigned to Win+S / Win+Q and the taskbar search button.
- **System Tray & Notifications** — Native tray icon overflow replacement and notification center integration.
- **Full styling** via Control styles.
- **Background translucency** tinting for the TopBar, and WindhawkBlur for flyouts and context menus.
- **Import / Export** — save or restore the entire configuration as JSON.

### Supported components

- Top taskbar (root, panels, every button)
- Flyout panels (Display, Sound, Wi-Fi, Bluetooth, Battery, Weather, Recycle Bin, Resource Monitor, Control Center, Media Player, System Tray, Notifications)
- Start menu and Search flyouts, including pinned apps, folders, search results, and quick controls
- Context menus (Start, Task buttons, Tray items, Search results, Start tiles)
- All flyouts and menus including submenus

### Finding targets

Run **[UWPSpy](https://github.com/m417z/UWPSpy/releases/)** against the TopBar's
`explorer.exe` process (the one started with `-tool-mod windhawk-topbar`), or
press **Ctrl+D** while hovering any TopBar element to show a small tooltip with
the element's `ClassName#Name`. Ctrl+D works on the top bar and inside any open
flyout or menu.

See also: [How to find targets using UWPSpy](https://github.com/bbmaster123/FWFU/blob/main/Guides/uwpspy.md).

## Style syntax

Every rule lives in **Control styles** and consists of a `Target` and one or
more `Styles` entries.

### Target syntax

| Syntax | Matches |
|--------|---------|
| `Button` | any `Button` by class name |
| `Button#StartButton` | a `Button` whose `Name` is `StartButton` |
| `StartButton` | a `Name`, or a class if no element by that name matches |
| `StackPanel > TextBlock` | a `TextBlock` whose direct parent is a `StackPanel` |
| `Grid > * > TextBlock` | a `TextBlock` with any chain of ancestors in between |
| `:root > Grid` | a root `Grid` with no parent FrameworkElement |
| `Button[3]` | the 3rd child of its parent |
| `Button[Width=200]` | a `Button` whose local `Width` is `200` |
| `Button@CommonStates` | an element exposing the `CommonStates` VisualStateGroup |
| `StartButton, SearchButton` | multiple targets separated by commas |

Comma-separated targets in a single rule are equivalent to writing one rule per
target with the same styles.

### Value syntax

| Syntax | Meaning |
|--------|---------|
| `Prop=Value` | set a property with a parsed value |
| `Prop:=<Xaml/>` | set a property with an inline XAML fragment |
| `$name` | substitute a value from **Style constants** |
| `Prop@VisualState=Value` | only apply while the element is in that VisualState |
| `Prop=>VarName` | capture the element's current `Prop` into `VarName` |
| `{{VarName}}` | substitute a captured variable |
| `{{W - 12}}` | arithmetic on captured variables (`+ - * /`, `min`, `max`, `?:`) |

Captured variables are per-XamlRoot and are evaluated in the visual tree, so a
consumer reads the value of the closest capturer above it in the tree. This is
useful for deriving sizes from live layout — for example capturing a
`TaskButton`'s `ActualWidth` and using it to size something else.

### Style constants

Style constants let you name a value once and reuse it across many rules. Define
them under **Style constants** as `name=value` pairs, then reference them with
`$name` anywhere in a style value:

    styleConstants:
      - 'NeonAccent=#8FD9F0'
      - 'NeonCard=#16243A'
      - 'GlassBlur=<WindhawkBlur BlurAmount="16" TintColor="#0E1B33" TintOpacity="0.65" />'

    controlStyles:
      - target: SettingsButton
        styles:
          - 'Background:=$NeonCard'
          - 'IconColor=$NeonAccent'

      - target: FlyoutBlurHost
        styles:
          - 'Background:=$GlassBlur'

Constants work in every value position, including inside `<WindhawkBlur …>`,
gradients, and XAML fragments. Style constants also support `@Dark` and `@Light`
suffixes (for example `CardBg@Dark=#1F242B` and `CardBg@Light=#D8FFFFFF`) so a
single theme can adapt automatically between Dark Mode and Light Mode. The OS27
GoldenGate theme uses two constants (`$GoldenGateBackground`,
`$GoldenGateBorder`) so a single edit retunes the whole look.

### Theme modes & @Dark / @Light

TopBar supports four theme modes in **TopBar Settings -> Appearance**:
**Dark Mode**, **Light Mode**, **Follow System** (tracks Windows
`AppsUseLightTheme`), and **Custom** (uses your custom tint, opacity, blur
amount, blur saturation, font color, and icon color).

If your theme is designed strictly for Dark Mode or Light Mode (for example
**GreenBar**, **Midnight Neon**, or **Neon Blue**), add `RequestedTheme=Dark`
(or `RequestedTheme=Light`) to `TopBarRoot` / `Grid#TopBarRoot` so it always
renders with matching text, flyout chrome, and icon colors regardless of the
user's TopBar theme mode:

    controlStyles:
      - target: Grid#TopBarRoot
        styles:
          - RequestedTheme=Dark
          - 'Background:=#242231'
          - 'IconColor=#00D6FF'

### Resource variables

Global settings can be overridden per theme or per mode under
**Resource variables** (`resourceVariables`). Every key supports optional
`@Dark` and `@Light` suffixes:

    resourceVariables:
      - variableKey: GlobalBackgroundColor@Dark
        value: '#101418'
      - variableKey: GlobalBackgroundColor@Light
        value: '#F5F7FA'
      - variableKey: GlobalTextColor@Light
        value: '#111111'
      - variableKey: GlobalIconColor@Light
        value: '#1A1A1A'

Supported keys: `GlobalBackgroundColor`, `GlobalBackgroundOpacity`,
`GlobalBlurAmount`, `GlobalBlurSaturation`, `GlobalTextColor`,
`GlobalIconColor`, `GlobalFontFamily`, `GlobalFontWeight`, `TopBarHeight`,
`TopBarCornerRadius`, `TopBarButtonsCornerRadius`, `FlyoutsCornerRadius`,
`FlyoutBorderBrush`, `FlyoutBorderThickness`, `FlyoutDividerColor`,
`ActivationPillColor`, `TaskButtonWidth`, and `TaskIconSize`.

## General

### Bar height

Use the **Bar height (DIP)** setting in the mod settings. The default is `40`.

### Bar background

Target:

    TopBarRoot

Style:

    Background:=<color>

For a blurred/translucent background, use a `WindhawkBlur` brush (see [Colors](#colors)).

### Bar corner radius

Target:

    TopBarRoot

Style:

    CornerRadius=<radius>

### Bar margin

Target:

    TopBarRoot

Style:

    Margin=<left>,<top>,<right>,<bottom>

Useful for floating the bar off the screen edge (e.g. `Margin=6,4,6,0`), and for
revealing the corner radius all the way around.

### Bar border

Target:

    TopBarRoot

Style:

    BorderBrush:=<color>
    BorderThickness=<number>

### Panels

The bar is split into four sections. Each is a `StackPanel` and can be styled
directly:

    LeftPanel
    CenterPanel
    TrayPanel
    ClockPanel

`TaskListPanel` is a sibling panel — the middle section holds either the task
list or the application-name button depending on the **App title button mode**
setting.

## Task list

### Task button content

The task button can show icons, text, or both. This is controlled by the **Task button content** setting. Options: `iconAndText`, `iconOnly`, `textOnly`.

### Task button Stylings

Target:

    TaskButton

Style:

    Background:=<color>
    BorderBrush:=<color>
    BorderThickness=<number>
    CornerRadius=<radius>
    Margin=<left>,<top>,<right>,<bottom>

### Task icon size

Target:

    TaskButtonIcon

Style:

    Width=<size>
    Height=<size>

### Task button text

Target:

    TaskButtonText

Style:

    Foreground=<color>
    FontSize=<size>

### Application name button

When **App title button mode** is set to `applicationButtons`, the middle section
shows a single button with the current foreground application's name:

    AppTitleButton
    AppTitleText

## Control center

### Status buttons

Targets:

    DisplayButton
    SoundButton
    WifiButton
    BluetoothButton
    BatteryButton
    WeatherButton
    RecycleBinButton
    ResourceButton
    SettingsButton
    ControlCenterButton
    MediaButton
    NotificationsButton
    TrayIconButton

Style:

    Background:=<color>
    BorderBrush:=<color>
    BorderThickness=<number>
    CornerRadius=<radius>

### Control Center Tiles

Inside the Control Center flyout, the grid toggles use shared element names. You can style all of them at once, or target specific ones via their parent chain:

    QuickToggleTile
    ControlCenterCustomizeButton
    ExpanderHeader

### Flyout panels

The flyout panel roots are:

    DisplayFlyoutRoot
    SoundFlyoutRoot
    WifiFlyoutRoot
    BluetoothFlyoutRoot
    BatteryFlyoutRoot
    WeatherFlyoutRoot
    RecycleBinFlyoutRoot
    ResourceFlyoutRoot
    MediaFlyoutRoot
    ControlCenterFlyoutRoot
    TrayFlyoutRoot
    NotificationsFlyoutRoot

Flyout shells (the presenter border behind every flyout) can be styled with:

    Canvas > FlyoutPresenter > Grid > Border#PART_BackgroundBorder

And context menu shells with:

    Canvas > MenuFlyoutPresenter > Grid > Border#PART_BackgroundBorder

A rule targeting `Border#PART_BackgroundBorder` on its own hits every flyout
and menu shell at once.

### Common flyout elements

Every control flyout shares these named elements:

    FlyoutBlurHost      — the blur host border behind the whole flyout
    FlyoutTitle         — the panel's title TextBlock
    FlyoutDivider       — 1px separators between sections
    FlyoutListRow       — clickable list rows (Wi-Fi networks, devices, …)
    FlyoutFooterLink    — "open the real Settings page" footer links

### Toggle switches

Toggle switches appear in the Wi-Fi and Bluetooth panel headers, and Control Center.

Targets:

    WifiHeaderToggle
    BluetoothHeaderToggle

Style:

    Width=<size>
    MinWidth=<size>

### Wi-Fi panel

    WifiHeaderGrid / WifiHeaderLeftStack / WifiHeaderRightStack
    WifiProgressRing
    WifiRefreshButton
    WifiNetworkRow
    WifiIcon
    WifiPasswordBox
    WifiConnectButton / WifiCancelButton

### Bluetooth panel

    BluetoothHeaderGrid / BluetoothHeaderLeftStack / BluetoothHeaderRightStack
    BluetoothProgressRing
    BluetoothRefreshButton
    BluetoothDeviceRow

### Media Player flyout

    MediaProgressBar
    MediaPositionText
    MediaEndText

The transport buttons inside the flyout are named `MediaTransportButton`; the
ones embedded in the topbar's Media button also use that name.

## Start menu

The TopBar Start menu is a XAML flyout. Its named elements include:

    StartMenuSearchBox        — app search field
    StartMenuPowerButton      — power menu button
    StartMenuAccountButton    — account panel button

The app catalog can show pinned apps, folders, and the full app list in one
scrollable view. Start Menu settings control pinned-section visibility, folders,
and the menu's screen alignment. The taskbar Start button and the keyboard
Start key can be configured to open this menu.

Folder shortcuts are rendered as buttons without individual XAML names; inspect
them in UWPSpy and target them by their parent chain. App tiles can be styled
through their common button template or by inspecting them in UWPSpy. Useful
targets include:

    StartMenuSearchBox
    StartMenuPowerButton
    StartMenuAccountButton
    StartMenuPinnedApps       — pinned-app grid
    StartMenuApps             — full app grid

## Search

The Search flyout exposes these named elements:

    SearchBlurHost            — background surface for the flyout
    SpotlightSearchBox        — search input
    SearchAnchor              — hidden placement anchor; do not style
    SearchResultRow           — individual result cards

Search can find apps by display name or executable, files, Settings pages and
subheadings, and Control Panel items. Some Windows settings expose an inline
toggle, while supported power-plan searches show a plan picker. Examples of
quick controls include Dark mode, Transparency effects, Night light, animation
effects, audio mute, pointer options, and accessibility keyboard features.
Availability depends on the Windows setting and the current system.

Search-result icons and cards can be styled with `SearchResultRow` and the
associated descendant controls. The search box also appears in the Start menu;
use `StartMenuSearchBox` to style that one.
## Media Player

Targets in the media button and its flyout:

    MediaButton
    MediaTransportButton      — previous / play-pause / next
    MediaProgressBar          — live progress bar in the flyout
    MediaPositionText         — current time (left of the bar)
    MediaEndText              — total length (right of the bar)

## Weather

Targets in the weather button and its flyout:

    WeatherButton / WeatherButtonContent
    WeatherIcon
    WeatherSearchBox
    WeatherSearchResults
    WeatherCityRow
    WeatherPickerCancel
    WeatherScrollLeft / WeatherScrollRight
    WeatherChangeLocation
    WeatherCityName
    WeatherCurrentTemp
    WeatherDesc
    WeatherMinMax
    WeatherDayButton
    WeatherHourlyHost
    WeatherHourlyCell

## Recycle bin

Targets in the recycle bin button and its flyout:

    RecycleBinButton / RecycleBinIcon
    RecycleBinSizeText
    RecycleBinCountText
    RecycleBinEmptyButton
    RecycleBinConfirmButton
    RecycleBinCancelButton
    RecycleBinWarning

## Resource monitor

Targets in the resource button and its flyout:

    ResourceButton / ResourceGrid
    ResourceCpuButton / ResourceRamButton / ResourceGpuButton / ResourceDiskButton
    ResourceFlyoutRoot
    ResourceTabPanel / ResourceTabActivePill
    ResourceCpuTab / ResourceCpuTabIcon / ResourceCpuTabText
    ResourceRamTab / ResourceRamTabIcon / ResourceRamTabText
    ResourceGpuTab / ResourceGpuTabIcon / ResourceGpuTabText
    ResourceDiskTab / ResourceDiskTabIcon / ResourceDiskTabText
    ResourceGraphBorder
    ResourceGraphCanvas
    ResourceContentGrid
    ResourceStatsGrid
    InfoIsland                - the component-info card above the graph
    InfoCpuLabel / InfoCpuName
    InfoRamLabel / InfoRamName
    InfoGpuLabel / InfoDiskLabel
    GpuSelector / DiskSelector - the GPU and Disk ComboBoxes
    StatLabel0..5 / StatValue0..5

## System Tray

Targets in the system tray flyout:

    TrayFlyoutRoot
    TrayIconRow
    TrayIconTile
    TrayIconTileImage
    TrayIconTileGlyph

## Notifications

Targets in the notifications flyout:

    NotificationsFlyoutRoot
    NotificationsClearAllButton
    NotificationsDoNotDisturbButton
    WindowsNotificationCard
    NotificationCloseButton
    NotificationShowMoreButton
    NotificationCloseAppButton
    OpenNativeNotificationsRow

## Colors

### Solid color

Use a color name (e.g. `Red`) or a hex code (e.g. `#FF0000`). Semi-transparent colors are supported (e.g. `#80FF0000`). Use `Transparent` for fully transparent.

### WindhawkBlur effect

For a blurred background, use the mod's built-in `WindhawkBlur` brush:

    Background:=<WindhawkBlur BlurAmount="10" TintColor="#80ff0000" />

- `BlurAmount`: Radius of blur.
- `TintColor`: Hex color (`#AARRGGBB` or `#RRGGBB`).
- `TintOpacity`: Overrides the alpha of `TintColor`.
- `Saturation` (or `TintSaturation`): Color saturation from `0` (monochrome) to `2` (200%).
- Mode-specific attributes: `Dark`, `Light`, `BlurAmount@Dark` / `BlurAmount@Light`, `TintColor@Dark` / `TintColor@Light`, `TintOpacity@Dark` / `TintOpacity@Light`, `Saturation@Dark` / `Saturation@Light` (plus `Dark*` / `Light*` aliases and `{ThemeResource ...}`).

`TintColor` and `TintOpacity` are both optional. Leaving both off gives a plain
blur with no tint overlay:

    Background:=<WindhawkBlur BlurAmount="18" />

Mode-aware example:

    Background:=<WindhawkBlur BlurAmount="30" Dark="#A6000000" Light="#99FFFFFF" />
    Background:=<WindhawkBlur BlurAmount@Dark="60" BlurAmount@Light="40" TintColor@Dark="#000000" TintOpacity@Dark="0.65" TintColor@Light="#FFFFFF" TintOpacity@Light="0.6" Saturation@Dark="2.0" Saturation@Light="2.0" />

WindhawkBlur can be used on any brush-typed property, not just `Background`:
`Fill`, `BorderBrush`, `Stroke`, and so on. It works on the top bar, all
flyouts, and all context menus and submenus.

### Gradient

Use XAML gradient brushes:

    Background:=<LinearGradientBrush StartPoint="0,0.5" EndPoint="1,0.5"><GradientStop Color="Yellow" Offset="0.0" /><GradientStop Color="Red" Offset="0.25" /><GradientStop Color="Blue" Offset="0.75" /><GradientStop Color="LimeGreen" Offset="1.0" /></LinearGradientBrush>

### Image

Use an image as background:

    Background:=<ImageBrush Stretch="UniformToFill" ImageSource="<image>" />

Replace `<image>` with a URL or local file path.

---

## Work in progress

*This document is a work in progress, contributions are welcome.*
