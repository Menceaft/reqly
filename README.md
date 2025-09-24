# Reqly Language Support for VS Code

![Reqly Logo](https://github.com/Menceaft/reqly/blob/master/icons/reqly-icon.png)

Reqly is a lightweight experimental programming language with:
- **Optional typing** (like TypeScript)
- **`let` keyword** for variable declarations
- **`ref` keyword** for passing by reference
- **Simple syntax** using semicolons or newlines
- **Readable blocks** with braces `{ }` (configurable later)

This VS Code extension adds **syntax highlighting**, **basic snippets**, and **file icon support** for `.req` files.

---

## Features

- Syntax highlighting for `.req` files  
- Snippets for `let`, `ref`, and function definitions  
- Custom file icon for `.req` source files  
- Lightweight grammar for quick prototyping  

---

## Installation

1. Download the latest `.vsix` release from [Releases](https://github.com/yourusername/reqly-vscode/releases).  
2. In VS Code, press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> → **Install from VSIX...**  
3. Select your `reqly-0.0.1.vsix` file.  

---

## Usage

- Create a new file with the extension `.req`  
- Start coding in Reqly 🚀  
- Example:

```reqly
let x: int = 5;

fn double(ref n: int) {
    n = n * 2;
}

double(ref x);
print(x); // 10
Requirements
Visual Studio Code 1.85.0 or higher

Roadmap
 Syntax highlighting improvements

 Auto-formatting

 IntelliSense / autocomplete

 Debugging support

Contributing
Pull requests are welcome 💡.
For major changes, please open an issue first to discuss what you would like to change.

License
MIT