# Dynafetch Lua API

Dynafetch is a terminal CLI tool that displays system information in a customizable way. This wiki outlines the Lua API functions available for creating custom configurations and themes.

## Table of Contents
- [Configuration](#configuration)
- [Core Functions](#core-functions)
  - [`go_getConfigPath()`](#go_getconfigpath)
  - [`go_getLogo()`](#go_getlogofilepath-style)
  - [`go_getTermSize()`](#go_gettermsize)
  - [`go_print()`](#go_printstring)
- [Information Retrieval Functions](#information-retrieval-functions)
  - [`go_getHostInfo()`](#go_gethostinfodesiredinfo)
  - [`go_getCpu()`](#go_getcpu)
  - [`go_getDisk()`](#go_getdiskcolorlow-colormedium-colorhigh)
  - [`go_getSwap()`](#go_getswapcolorlow-colormedium-colorhigh)
  - [`go_getRam()`](#go_getramcolorlow-colormedium-colorhigh)
  - [`go_getMonitorResolution()`](#go_getmonitorresolution)
- [Formatting and Utility Functions](#formatting-and-utility-functions)
  - [`go_getColorSwatch()`](#go_getcolorswatchnumberofcolors-startcolor-shape-shapewidth-separateafter)
  - [`go_colorize()`](#go_colorizecolorcode-string)
  - [`go_len()`](#go_lenstring)
  - [`go_centerString()`](#go_centerstringreferencewidth-itemwidth-item)
  - [`go_appendHorizontal()`](#go_appendhorizontalitemfront-itemafter-linenumberitemfront-linenumberitemafter)

---

## Configuration

Dynafetch looks for its main configuration file at:
`~/.config/dynafetch/config.lua`

Additional data files, such as `.toml` files for logos, should also be placed in this directory.

> **Note on Colors:** Color codes used in various functions are standard 8-bit terminal colors, ranging from `0` to `255`.

---

## Core Functions

### `go_getConfigPath()`
Returns the full path to the Dynafetch configuration directory.

- **Returns:**
  - `configPath` (string): The path to `~/.config/dynafetch`.

### `go_getLogo(filePath, style)`
Retrieves ASCII art from a specified TOML file.

- **Parameters:**
  - `filePath` (string): The path to the TOML file containing the ASCII art.
  - `style` (string): The desired style of the logo. Accepted values are: `"long"`, `"small"`, `"short"`.
- **Returns:**
  - `logo` (string): A multiline string containing the ASCII art.
  - `logoWidth` (number): The width of the logo as defined in the TOML file.
  - `logoHeight` (number): The height of the logo as defined in the TOML file.
- **Example Usage:**
  ```lua
  CONFIG_PATH = go_getConfigPath()

  -- The names of the TOML files are arbitrary.
  LOGO_PATH = CONFIG_PATH .. "/logos.toml"
  EXTRA_PATH = CONFIG_PATH .. "/extra.toml"

  local logo, logoWidth, logoHeight = go_getLogo(LOGO_PATH, "long")
  local art, artWidth, artHeight = go_getLogo(EXTRA_PATH, "long")
  ```

### `go_getTermSize()`
Returns the current dimensions of the terminal window.

- **Returns:**
  - `terminalHeight` (number): The height of the terminal in rows.
  - `terminalWidth` (number): The width of the terminal in columns.

### `go_print(string)`
Prints the provided string to the terminal.

- **Parameters:**
  - `string` (string): The content to be printed.

---

## Information Retrieval Functions

### `go_getHostInfo(desiredInfo)`
Retrieves specific host information.

- **Parameters:**
  - `desiredInfo` (string): The type of information to retrieve. Accepted values are:
    | Value          | Description                          |
    | :------------- | :----------------------------------- |
    | `"os"`         | Operating System name                |
    | `"distro"`     | Distribution name                    |
    | `"hostname"`   | System hostname                      |
    | `"kernel"`     | Kernel version                       |
    | `"architecture"` | System architecture (e.g., `x86_64`)   |
    | `"family"`     | OS family (e.g., `Linux`, `Darwin`)    |
    | `"uptime"`     | System uptime                        |
- **Returns:**
  - `info` (string): The requested host information.

### `go_getCpu()`
Returns a string containing CPU information.
- **Returns:**
  - `cpuInfo` (string): CPU model and details.

### `go_getDisk(colorLow, colorMedium, colorHigh)`
Retrieves disk usage with color-coded percentages based on thresholds.
- **Thresholds:** Low: `< 30%`, Medium: `30%-80%`, High: `> 80%`.
- **Parameters:**
  - `colorLow` (number): Color code for low usage.
  - `colorMedium` (number): Color code for medium usage.
  - `colorHigh` (number): Color code for high usage.
- **Returns:**
  - `diskInfo` (string): The formatted and colorized disk usage information.

### `go_getSwap(colorLow, colorMedium, colorHigh)`
Retrieves swap usage with color-coded percentages based on thresholds.
- **Thresholds:** Low: `< 30%`, Medium: `30%-80%`, High: `> 80%`.
- **Parameters:**
  - `colorLow` (number): Color code for low usage.
  - `colorMedium` (number): Color code for medium usage.
  - `colorHigh` (number): Color code for high usage.
- **Returns:**
  - `swapInfo` (string): The formatted and colorized swap usage information.

### `go_getRam(colorLow, colorMedium, colorHigh)`
Retrieves RAM usage with color-coded percentages based on thresholds.
- **Thresholds:** Low: `< 30%`, Medium: `30%-80%`, High: `> 80%`.
- **Parameters:**
  - `colorLow` (number): Color code for low usage.
  - `colorMedium` (number): Color code for medium usage.
  - `colorHigh` (number): Color code for high usage.
- **Returns:**
  - `ramInfo` (string): The formatted and colorized RAM usage information.

### `go_getMonitorResolution()`
Returns the resolution of the primary monitor.
- **Returns:**
  - `resolution` (string): The monitor resolution (e.g., `"1920x1080"`).

---

## Formatting and Utility Functions

### `go_getColorSwatch(numberOfColors, startColor, shape, shapeWidth, separateAfter)`
Generates a color swatch from the terminal's palette.

- **Parameters:**
  - `numberOfColors` (number): How many colors to include (max 16).
  - `startColor` (number): The starting color index. Use `1` to skip the first color (often the background color of the terminal).
  - `shape` (string): The string used as a swatch block (e.g., `"■"` or `" ● "`).
  - `shapeWidth` (number): The visible width of the `shape` string.
  - `separateAfter` (number): Start a new line after this many colors. Use `0` for a single line.
- **Returns:**
  - `swatchLength` (number): The visible length of the swatch string (ignores ANSI codes).
  - `swatchString` (string): The generated color swatch string.

### `go_colorize(colorCode, string)`
Applies an ANSI color code to a string.

- **Parameters:**
  - `colorCode` (number): The color code (`0-255`) to apply.
  - `string` (string): The string to colorize.
- **Returns:**
  - `colorizedString` (string): The input string prepended with ANSI color escape codes.

### `go_len(string)`
Calculates the visible length of a string, ignoring ANSI escape codes.

- **Parameters:**
  - `string` (string): The string to measure, which may contain color codes.
- **Returns:**
  - `length` (number): The visible character count of the string.
> **Recommendation:** Always use `go_len()` to measure strings that might be colorized to ensure accurate layout calculations.

### `go_centerString(referenceWidth, itemWidth, item)`
Centers a string within a given width by adding leading spaces.

- **Parameters:**
  - `referenceWidth` (number): The total width to center within (e.g., terminal width).
  - `itemWidth` (number): The visible width of the `item` (use `go_len()` to get this).
  - `item` (string): The string to be centered.
- **Returns:**
  - `centeredItem` (string): The item with leading spaces for centering.

### `go_appendHorizontal(itemFront, itemAfter, lineNumberItemFront, lineNumberItemAfter)`
Joins a single line from two (potentially multiline) strings horizontally.

- **Parameters:**
  - `itemFront` (string): The first string (e.g., a multiline logo).
  - `itemAfter` (string): The second string (e.g., a line of system info).
  - `lineNumberItemFront` (number): The line number to extract from `itemFront`.
  - `lineNumberItemAfter` (number): The line number to extract from `itemAfter`.
- **Returns:**
  - `combinedLine` (string): A single string concatenating the two specified lines.
- **Example:**
  ```lua
  local logo, logoWidth, logoHeight = go_getLogo(LOGO_PATH, "long")
  local kernel = go_getHostInfo("kernel")

  -- Combines the 3rd line of the logo with the kernel info string.
  -- Since kernel is a single line, its line number is 1.
  local combinedLine = go_appendHorizontal(logo, kernel, 3, 1)
  ```
