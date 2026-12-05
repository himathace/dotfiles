# Dotfiles

personal Linux configuration files (dotfiles), managed using [GNU Stow](https://www.gnu.org/software/stow/).

## 📂 Repository Structure

```text
dotfiles/
├── alacritty/
│   └── .config/
│       └── alacritty/
│           ├── alacritty.toml
│           └── catppuccin-mocha.toml
│
├── i3/
│   └── .config/
│       └── i3/
│           └── config
│
└── nvim/
    └── .config/
        └── nvim/
            └── lua/
            └── init.lua
            └── lazy-lock.json
            └── lazyvim.json
            └── stylua.toml

```

## 📦 Installation

### 1. Install GNU Stow

GNU Stow is a symlink manager that makes it easy to manage and organize dotfiles.

**Debian / Ubuntu:**

```bash
sudo apt update
sudo apt install stow
```

### 2. Clone the Repository

```bash
git clone https://github.com/himathace/dotfiles.git
```

### 3. Navigate to the Repository

```bash
cd dotfiles
```

### 4. Use GNU Stow

Run the following command to create symlinks for all configurations:

```bash
stow alacritty i3 nvim
```

Stow automatically links the configuration files into their corresponding locations inside your home directory.

## 🛠️ Managing Configurations

**Install a specific configuration:**

```bash
stow i3
```

**Install multiple configurations:**

```bash
stow alacritty i3
```

**Remove a configuration:**

```bash
stow -D i3
```

**Remove all configurations:**

```bash
stow -D alacritty i3 nvim
```

**Restow configurations (remove and recreate symlinks):**

```bash
stow -R alacritty
```
