# Rojo File Visualizer

A VS Code extension for visualizing Rojo project files.

## Features

This extension is currently in development.

## Requirements

- VS Code 1.80.0 or higher

## Getting Started

### Development Setup

1. Install dependencies:
```bash
npm install
```

2. Compile the extension:
```bash
npm run compile
```

3. Press F5 to open a new window with your extension loaded.

4. Run your command from the command palette by pressing (Ctrl+Shift+P or Cmd+Shift+P on Mac) and typing "Hello World".

5. Set breakpoints in your code inside `src/extension.ts` to debug your extension.

6. Find output from your extension in the debug console.

### Making Changes

- You can relaunch the extension from the debug toolbar after changing code in `src/extension.ts`.
- You can also reload (`Ctrl+R` or `Cmd+R` on Mac) the VS Code window with your extension to load your changes.

## Project Structure

```
.
├── .vscode/
│   ├── launch.json    # Debugger configuration
│   └── tasks.json     # Build tasks
├── src/
│   └── extension.ts   # Extension entry point
├── package.json       # Extension manifest
├── tsconfig.json      # TypeScript configuration
└── README.md         # This file
```

## Release Notes

### 0.0.1

Initial release

## Contributing

Contributions are welcome!

## License

[Add your license here]

