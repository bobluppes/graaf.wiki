# Development Setup
This page describes the minimal development setup to facilitate contributing to the project. This document assumes you are working on a Linux system, specific instructions might differ depending on your OS.

## Formatting
All source files are formatted according to the predefined `clang-format` `Google` style. In the CI this is enforced by checking the source files with `clang-format` version 15 using the provided `.clang-format` file.

### Format locally
It is advised to format your changes locally before pushing.

#### Requirements
- `clang-format` version 15

```bash
# At project root
clang-format --style=file -i **/*.cpp **/*.h **/*.tpp
```

#### Integration with vscode
On vscode you can install the extension `xaver.clang-format`. With the following settings, your IDE can then be configured to use `clang-format` on saving a file:

```json
"clang-format.executable": "clang-format"
"clang-format.assumeFilename": ".clang-format"

"editor.defaultFormatter": "xaver.clang-format"
"editor.formatOnSave": true
```