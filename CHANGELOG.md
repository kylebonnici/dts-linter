# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [0.6.0] - 2026-12-07

### Added

- Filenames can now be passed as positional arguments in addition to the existing `--file` option.

### Security

- Update dependency to address:
  - CVE-2026-137197
  - CVE-2026-137198
  - CVE-2026-137199

## [0.5.3] - 2026-10-27

### Security

- Update dependency to address:
  - CVE-2023-54404

### Fixed

- Bump up `devicetree-language-server` to version 0.14.4 to address:
  - non-idempotent formatting of files containing `#ifdef` blocks when node and property sorting are enabled.

## [0.5.2] - 2026-10-22

### Security

- Update dependency to address:
  - CVE-2026-13149
  - CVE-2026-14257
  - CVE-2026-69152
  - CVE-2026-102277
  - CVE-2026-102278
  - CVE-2026-102276

### Fixed

- Bump up `devicetree-language-server` to version 0.14.3 to address:
  - non-idempotent formatting of files containing `#ifdef` blocks when node and property sorting are enabled.

## [0.5.1] - 2026-05-23

### Changed

- Bump up `devicetree-language-server` to version 0.9.4 to address:
  - Function like macros can have white space when called provided macro definition is found.
    example `prop=<FOO (20)>;` is interpreted as `prop=<10 (20)>;` if `#define FOO 10` is defined
    while `prop=<FOO (20)>;` is interpreted as `prop=<20>;` if `#define FOO(x) x` is defined. If `FOO`
    is not defined then `Unknown macro` is showed in diagnostics. NOTE: when formatting a file, it is
    parsed as a standalone. Hence the macro definition MUST be in the same file.

### Changed

- Added .keymap used by [ZMK](https://github.com/zmkfirmware/zmk) to default file format when no `--file` is passed.

### Fixed

- Added CLI option to set line width [Contribution by [urob](https://github.com/urob)]
- Added CLI options to use spaces for indent, indent width, and default filetypes [Contribution by [urob](https://github.com/urob)]
- Fixed false-positive formatting failure when diagnostics are present. [Fixed by [urob](https://github.com/urob)]
- Fixed log message when diff is not able to be generated.
- Bump up `devicetree-language-server` to version 0.9.4 to address:
  - Fixed `#` stringification in function-like macros. [Fixed by [urob](https://github.com/urob)]
  - Fixed Unknown syntax error with multiple elif branches. [Contribution by [urob](https://github.com/urob)]
  - Fixed idempotence violation when formatting multiline comments inside arrays.
  - Fixed showing and applying formatting issue from virtual documents. [Contribution by [urob](https://github.com/urob)]
  - Fixed idempotence violation when formatting long lines inside disabled #if guards. [Contribution by [urob](https://github.com/urob)]
  - Fixed file corruption when using `insertSpaces=true` inside disabled #if guards. [Contribution by [urob](https://github.com/urob)]
  - Fixed formatting configuration default `defaultFormatter` to `KyleMicallefBonnici.dts-lsp` [Contribution by [yijiyang](https://github.com/yijiyang)]

## [0.5.0] - 2026-04-01

### Added

- Add CLI arguments:
  `--disableBaseFormattingRules` Disable base formatting rules (default: false).
  `--disableIndentExpressions` Disable indentation for expressions when formatting (default: false).
  `--disableRemoveDuplicateProperties` Disable removal of duplicate properties in the same scope when formatting (default: false).
  `--disableRemoveEmptyReferences` Disable removal of empty references when formatting (default: false).
  `--enableRemoveEmptyNodes` Enable removal of empty nodes when formatting (default: false).
  `--enableRemoveEmptyRoots` Enable removal of empty root nodes when formatting (default: false).
  `--enableSortNodesAndProperties` Enable sorting of nodes and properties when formatting (default: false).
  `--sortNodesNodesBy <none|name|type>` When sorting nodes, sort by name or type (default: none).
  `--enableSortPropertiesAlphabetically` Enable sorting of properties alphabetically when formatting (default: false).

## [0.4.1] - 2026-02-28

### Security

- Update dependency to address CWE-1333, CWE-407

### Changed

- `#includes` are no longer indented to match the depth of the node they are in.

### Added

- Formatting: removes lines ending with `\` when this is not required.
- Formatting: node names are formatted to not have `0x` and `ULL`
- Diagnostic error when using `ranges;` and `#address-cells` or `#size-cells` of the node
  declaring ranges does not match the `#address-cells` or `#size-cells` of the parent node.

### Fixed

- Formatting: Remove extra space between `>` or `]` when token before is from some comment
- Default value for properties is now considered when using zephyr bindings and property
  does not exists in context.

## [0.4.0] - 2026-02-04

### Security

- Update dependency to address CWE-1333, CWE-400 and CWE-1333

### Removed

- Remove cli argument `--processIncludes`

### Added

- Bump up `devicetree-language-server` to version 0.8.0 to:
  - Formatting `Remove trailing whitespace at the end of file.` diagnostic line number was always
    reported one line too forward.
- Added experiments cli argument `--diagnosticsConfig` to allow `--diagnosticsFull` to have more
  complex text cases
- Formatting of expressions will now indent to align with the group they are in example:

Was

```devicetree
dmas = <&dma2 1 0 (STM32_DMA_MODE_NORMAL | STM32_DMA_PRIORITY_HIGH |
 		STM32_DMA_16BITS) 0>;
```

Now

```devicetree
dmas = <&dma2 1 0 (STM32_DMA_MODE_NORMAL | STM32_DMA_PRIORITY_HIGH |
				   STM32_DMA_16BITS) 0>;
```

### Added

- Bump up `devicetree-language-server` to version 0.8.0 to:
  - Formatting `Remove trailing whitespace at the end of file.` diagnostic line number was always
    reported one line too forward.
- Formatting of expressions will now indent to align with the group they are in example:

Was

```devicetree
dmas = <&dma2 1 0 (STM32_DMA_MODE_NORMAL | STM32_DMA_PRIORITY_HIGH |
 		STM32_DMA_16BITS) 0>;
```

Now

```devicetree
dmas = <&dma2 1 0 (STM32_DMA_MODE_NORMAL | STM32_DMA_PRIORITY_HIGH |
				   STM32_DMA_16BITS) 0>;
```

### Fixed

- Corrected CLI help from `--includes` and `--bindings` to `--include` and `--binding`

## [0.3.9] - 2025-12-07

### Added

- Bump up `devicetree-language-server` to version 0.7.3 to address:
  - Hanging when formatting certain cases of long line wrapping.
  - Performance when formatting multiple disabled `#ifdef/#if` blocks.
  - Formatting comments in `#ifdef/#if` blocks when these are the only content.
  - Long line wrapping when value does not exceed the limit but the `>,` do.

## [0.3.8] - 2025-12-02

### Added

- Bump up `devicetree-language-server` to version 0.7.1 to address:
  - Formatting node address to lowercase hex
  - Formatting reg hex values to lowercase hex

## [0.3.7] - 2025-11-29

### Fixed

- Bump up `devicetree-language-server` to version 0.7.0 to address:
  - Formatting of properties when under nodes
  - Formatting of Node when defined inside a Macro block
  - Formatting of property values when these exceed wordWrapColumn

## [0.3.6] - 2025-11-04

### Change

- Harden starting of dts-lsp server by using the absolute path of Node.js
  that was used to start the dts-linter it self

## [0.3.5] - 2025-11-04

### Fixed

- Bump up `devicetree-language-server` to version 0.6.7 to address:
  - Formatting issue with trailing whitespace on windows.
- Fixed issue with dts-linter not starting up at all on windows.

## [0.3.4] - 2025-11-02

### Fixed

- Bump up `devicetree-language-server` to version 0.6.6 to address:
  - Formatting of comments used in MACRO params.

## [0.3.3] - 2025-10-29

### Fixed

- Bump up `devicetree-language-server` to version 0.6.4 to address:
  - Formatting issue where arguments of a MACRO call are forced on one line.
  - Formatter would not format first value after `(` properly when the value
    is not on the same line as `(`
  - Issue with parser when processing files that use macros to generate code.

## [0.3.2] - 2025-10-24

### Fixed

- Bump up `devicetree-language-server` to version 0.6.3 to address `undefined` in
  annotation messages.

## [0.3.1] - 2025-10-24

### Fixed

- JSON output is now written directly to stdout and awaited before process exists
  to prevent truncation caused by buffered output.

## [0.3.0] - 2025-10-22

### Added

- `--threads` Flag to process files in parallel. Default is 1

### Changed

- Renamed `--outputType` flag to `--outputFormat`
- Renamed `--outFile` flag to `--patchFile`
- Renamed `--files` flag to `--file`
- Renamed `--includes` flag to `--include`
- Renamed `--bindings` flag to `--binding`
- JSON Output will return one Object result at the end

## [0.2.1] - 2025-09-16

### Added

- `--outputType` Flag to configure output type. Defaults to auto.
- `--version` Flag to return the version of the dts-linter.

### Changed

- Moved `--annotate` flag to `--outputType`

## [0.2.0] - 2025-09-16

### Added

- `--annotate` Flag to force output to be GitHub Actions-compatible annotations.

## [0.1.2] - 2025-09-15

### Changes

- Make output dist smaller

### Fixed

- Output message for cwd used when `--files` is not used

## [0.1.1] - 2025-09-15

### Fixed

- Output message when using `--formatFixAll`

## [0.1.0] - 2025-09-12

### Added

- First stable release
