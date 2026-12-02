# NoIslands theme for TopBar For Windows Mod

This Theme makes the TopBar not have the islands. It makes it cover full width and height of the grid.

**Author**: [WasiXGamer](https://github.com/wasixgamer)

![Screenshot](screenshot.png)


## Installation

To import the theme styles:

* Open the TopBar for Windows mod in Windhawk.
* Go to the "Settings" tab and select "Textual mode".
* Copy the content below to the text box and click "Save settings".

<details>
<summary>Content to import (click to expand)</summary>

```yaml

controlStyles:
  - target: 'Grid#TopBarRoot'
    styles:
      - Margin=0
      - CornerRadius=0
  - target: 'Grid#TopBarRoot > StackPanel > Button'
    styles:
      - Background=transparent
      - BorderBrush=transparent
  - target: 'Grid#TopBarRoot > StackPanel > Button#ResourceButton > ContentPresenter#ContentPresenter > Grid#ResourceGrid'
    styles:
      - Background=transparent
  - target: 'Grid#TopBarRoot > StackPanel > Button#ResourceButton > ContentPresenter#ContentPresenter > Grid#ResourceGrid > Button > ContentPresenter#ContentPresenter'
    styles:
      - Background=transparent
      - BorderBrush=transparent
  - target: 'Canvas > FlyoutPresenter > Grid > Border#PART_BackgroundBorder > ContentPresenter > Viewbox#TopBarScaler > Border > Grid#BarRoot > Grid#TopBarRoot > StackPanel#RightPanel > StackPanel#PinnedTrayPanel'
    styles:
      - Background=transparent
      - BorderBrush=transparent
  - target: 'Button#TaskButton'
    styles:
      - Background=transparent
      - BorderBrush=transparent
  - target: AppTitleButton
    styles:
      - Background=transparent
      - BorderBrush=transparent

```
</details>
