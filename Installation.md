# Installation

Hexen runs in a web browser. You need [Bun](https://bun.sh) to install its dependencies and to start the local web server, and Git to get the code.

## Requirements

- Git
- Bun (the project uses Bun as its only package manager)
- A current web browser (Firefox, Chromium or another browser with canvas support)

## Arch Linux

The steps below are tested on a clean Arch Linux system. For other systems see [Other Linux distributions](#other-linux-distributions) and [macOS and Windows](#macos-and-windows).

1. Install Git and Bun. Bun is in the AUR as `bun-bin`; this example uses the AUR helper `yay`:

   ```sh
   sudo pacman -S --needed --noconfirm git
   yay -S --noconfirm bun-bin
   ```

2. Get the code and install the dependencies:

   ```sh
   git clone https://github.com/Luquas95/Hexen.git
   cd Hexen
   bun install
   ```

   `bun install` lists the installed packages, among them `blit386`, `@blit386/kit` and `vite`.

3. Check that everything works. `bun test` runs the rule tests and must end with `0 fail`; `bun --version` prints the Bun version:

   ```sh
   bun test
   bun --version
   ```

## Other Linux distributions

1. Install Git, curl and unzip with your distribution's package manager (for example `sudo apt install git curl unzip` on Debian or Ubuntu, `sudo dnf install git curl unzip` on Fedora).
2. Install Bun with the official install script. It installs Bun into `~/.bun` and adds it to your shell profile; for the current terminal, add it to `PATH` yourself:

   ```sh
   curl -fsSL https://bun.sh/install | bash
   export PATH="$HOME/.bun/bin:$PATH"
   ```

3. Get the code, install the dependencies and check that everything works:

   ```sh
   git clone https://github.com/Luquas95/Hexen.git
   cd Hexen
   bun install
   bun test
   bun --version
   ```

   `bun test` must end with `0 fail`; `bun --version` prints the Bun version.

Then continue with [Start the game](#start-the-game).

## macOS and Windows

Install Git and Bun as described in the official guides: [Git downloads](https://git-scm.com/downloads) and [Bun installation](https://bun.sh/docs/installation). Then run the same commands as in step 3 of [Other Linux distributions](#other-linux-distributions) in a terminal (on Windows in PowerShell), and continue with [Start the game](#start-the-game).

## Start the game

In the `Hexen` folder run:

```sh
bun run dev
```

The command prints a local address, by default `http://localhost:5173/`. Open it in your browser. The title screen appears (see [Getting Started](Getting-Started)). Stop the server with `Ctrl+C` in the terminal.

## Update

In the `Hexen` folder:

```sh
git pull
bun install
```

## Uninstall

Delete the `Hexen` folder. To remove Bun as well, run `yay -Rns bun-bin` on Arch Linux, or delete the `~/.bun` folder if you used the install script. Your best score and the sound setting are stored in the browser (see [Settings](Settings)); clear the site data for `localhost` in your browser to remove them.
