# GreenBar theme for TopBar For Windows Mod

This Theme makes the TopBar Dark Green.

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
  - target: TopBarRoot
    styles:
      - RequestedTheme=Dark
      - 'Background:=#102A27'
      - 'IconColor=#7FD1C4'
  - target: 'Grid#TopBarRoot > StackPanel > Button'
    styles:
      - 'Background:=#27403C'
  - target: 'Grid#TopBarRoot > StackPanel > Button#ResourceButton > ContentPresenter#ContentPresenter > Grid#ResourceGrid'
    styles:
      - Background=transparent
  - target: 'Grid#TopBarRoot > StackPanel > Button#ResourceButton > ContentPresenter#ContentPresenter > Grid#ResourceGrid > Button > ContentPresenter#ContentPresenter'
    styles:
      - 'Background:=#27403C'
  - target: 'Canvas > FlyoutPresenter > Grid > Border#PART_BackgroundBorder > ContentPresenter > Viewbox#TopBarScaler > Border > Grid#BarRoot > Grid#TopBarRoot > StackPanel#RightPanel > StackPanel#PinnedTrayPanel'
    styles:
      - 'Background:=#27403C'
  - target: 'Button#TaskButton'
    styles:
      - 'Background:=#27403C'
  - target: AppTitleButton
    styles:
      - 'Background:=#27403C'
  - target: MediaTransportButton
    styles:
      - 'Background:=#1B2E2B'
  - target: 'Canvas > FlyoutPresenter > Grid > Border#PART_BackgroundBorder'
    styles:
      - 'IconColor=#7FD1C4'
      - 'Background:=#1B2E2B'
  - target: FlyoutBlurHost
    styles:
      - 'Background:=#1B2E2B'
  - target: 'Canvas > MenuFlyoutPresenter > Grid > Border#PART_BackgroundBorder'
    styles:
      - 'Background:=#1B2E2B'

```
</details>
