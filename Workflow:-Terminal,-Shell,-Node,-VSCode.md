## 🚂 Outline

- [Introduction](#-introduction)
- [Terminal Basics](#-terminal-basics)
- [Shell (ZSH) and Oh My Zsh](#-shell-zsh-and-oh-my-zsh)
- [Installing Node.js using NVM](#-installing-nodejs-using-nvm)
- [Code Editor: Visual Studio Code](#-using-a-code-editor-visual-studio-code)

## 🚀 Introduction

- 🎥 [Working with Data and APIs in JavaScript](https://thecodingtrain.com/tracks/data-and-apis-in-javascript)
- 🎥 [2018 Workflow Series](https://thecodingtrain.com/tracks/2018-workflow)
- 🎥 [Git and GitHub for Poets](https://thecodingtrain.com/tracks/git-and-github-for-poets)

## 💻 Terminal Basics

- 🍎 **Mac Users:** Use terminal found under Applications > Utilities or download [iTerm](https://iterm2.com/).
- 🪟 **Windows Users:** You might use the Command Prompt or PowerShell.
- [Read about Unix on Wikipedia](https://en.wikipedia.org/wiki/Unix)
- Unix Commands Covered
  - `echo`: Print text to the terminal.
  - `cd`: Change directory.
  - `pwd`: Print working directory. (🪟 just `cd` without arguments)
  - `ls`: List the contents of a directory. (🪟 `dir`)

## 🐚 Shell (ZSH) and Oh My Zsh

- [Z Shell](https://zsh.sourceforge.io/)
- [Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh) for more details and installation instructions.
- [curl](https://curl.se/)
- 🪟 **Windows Users:** You can look into something like [starship.rs](https://starship.rs/) for terminal customization.

## 📦 Installing Node.js using NVM

You can install node.js through the node website or using NVM (Node Version Manager). For the tutorials, using Node version 18.18 is recommended.

- [Node.js official website](https://nodejs.org/)
- [NVM GitHub repository](https://github.com/nvm-sh/nvm)
- 🪟 **Windows Users:** [NVM for windows GitHub repository](https://github.com/coreybutler/nvm-windows)


```sh
source ~/.zshrc
```

- NVM Commands covered
  - `nvm install <version>`: Install a specific version of Node.
  - `nvm use <version>`: Switch to a specific version of Node.
  - `nvm list`: List installed Node versions.
  - `nvm alias default <version>`: Set the default version of Node.
- Confirm node.js version

```sh
node --version
```

## 📝 Using a Code Editor: Visual Studio Code

- [Visual Studio Code website](https://code.visualstudio.com/)
- [Prettier Extension](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

### Settings

```json
{
  "editor.tabSize": 2,
  "editor.renderWhitespace": "all",
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "javascript.preferences.quoteStyle": "single",
  "prettier.singleQuote": true,
  "editor.fontSize": 24,
  "editor.wordWrapColumn": 120,
  "prettier.printWidth": 120,
  "diffEditor.hideUnchangedRegions.enabled": true
}
```

### `code` command

- [VSCode Command Line Interface](https://code.visualstudio.com/docs/editor/command-line)

### Running a p5.js sketch

- Create `index.html` file along with `sketch.js`
- Install [Live Preview](https://marketplace.visualstudio.com/items?itemName=ms-vscode.live-server) extension.
- 🎥 See more in [Hosting a p5.js sketch with GitHub Pages](https://thecodingtrain.com/tracks/p5-tips-and-tricks/more-p5/github-pages-hosting)
