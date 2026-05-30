# LealLang - VS Code Syntax Highlighting

Syntax highlighting for [LealLang](https://github.com/LealLang/LealLang) (`.ll`) files in Visual Studio Code.

## Features

- Keywords, control flow, and concurrency primitives
- String interpolation (`$"Hello, {name}"`)
- Built-in types (`int`, `string`, `bool`, `List<T>`, `Dict<K,V>`, `Task<T>`, `Error`)
- UI component types (`Window`, `Button`, `Label`, `Panel`, etc.)
- Component declarations with IDs (`Button[save_button]`)
- UI references (`@Button[save_button]`)
- Built-in namespaces (`console`, `file`, `json`, `timer`, etc.)
- Single-line (`#`) and block (`/* */`) comments
- Numeric literals (integers and floats)

## Installation

### From VSIX (local)

```bash
cd vscode-leallang
npm install -g @vscode/vsce
vsce package
code --install-extension leallang-*.vsix
```

### From source (development)

```bash
cd vscode-leallang
code --install-extension .
```

## Supported File Extensions

- `.ll`
