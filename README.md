<h1 align="center">Fastfetch Config for Arch Linux</h1>

<p align="center">
  <strong>A clean, custom Fastfetch setup for Arch Linux</strong><br>
  Custom logo, colours and layout for OS, hardware and system info.
</p>

---

## Files

- `config.jsonc` — Fastfetch configuration
- `logo/` — logo used by the configuration

## Usage

Copy `config.jsonc` to your Fastfetch config directory, for example `~/.config/fastfetch/config.jsonc`, then run `fastfetch`.

## Requirements

- Arch Linux
- Fastfetch installed
- A terminal that supports images, for the kitty-icat logo

## Installation

1. Clone this repository.
2. Copy `config.jsonc` to `~/.config/fastfetch/`.
3. Copy the `logo/` folder to `~/.config/fastfetch/logo/`.

## Configuration

Everything is in `config.jsonc`:

- `logo` — logo source, type, size and padding
- `display` — separator and key width
- `modules` — the system information shown by Fastfetch

## What it shows

- OS, kernel and packages (pacman, flatpak and appimage)
- Display, window manager, desktop environment, terminal and shell
- CPU, GPU and memory
- OS age, uptime and colours

## Customization

- Change the logo by editing `logo.source` in `config.jsonc`.
- Change the colours and the layout by editing the modules in `config.jsonc`.
- Add or remove modules to show only the information you want.

## Troubleshooting

- If the logo is not visible, use a terminal that supports images and check `logo.source` in `config.jsonc`.
- If the configuration is not loaded, check that the file is at `~/.config/fastfetch/config.jsonc`.
- If the logo folder is missing, copy `logo/` to `~/.config/fastfetch/logo/`.

## FAQ

- Where does the config file go? To `~/.config/fastfetch/config.jsonc`.
- Do I need to restart the terminal after copying the config? No, just run `fastfetch` again.
- Can I use this config on another distribution? It is made for Arch Linux, so package counts and paths may differ elsewhere.

## Contributing

Contributions are welcome:

1. Fork this repository.
2. Create a branch for your change.
3. Open a pull request describing the change.

## License

This configuration is free to use and modify for personal use.

## Updating

- Pull the latest changes from this repository.
- Copy the updated `config.jsonc` and `logo/` folder to `~/.config/fastfetch/` again.
- Run `fastfetch` to check the new configuration.

## Examples

Run `fastfetch` in your terminal. You should see the custom logo on the left and your system information on the right: OS and kernel, packages, display and desktop environment, CPU, GPU and memory, uptime and colours.

To test a different configuration file without replacing yours, run `fastfetch --config /path/to/config.jsonc`.

## Supported terminals

The logo uses the kitty image protocol, so it is shown only in terminals that support images:

- Supported: Kitty, WezTerm, and other terminals with kitty graphics protocol support.
- Not supported: most plain terminals without image support — in those, Fastfetch shows the system information without the logo.

If your terminal does not show the logo, check the Troubleshooting section above.

## Known limitations

- The package count is designed for Arch Linux (pacman, flatpak and appimage); on other distributions it may be incomplete or inaccurate.
- The logo requires a terminal that supports images; otherwise only the text information is shown.
- The layout is tuned for a standard terminal size; in very narrow terminals some lines may wrap.

## Changelog

Changes to the configuration and to this README are tracked in the commit history of this repository. Each change is made through a pull request, so you can see what changed and when by browsing the commit history on `main`.

## Credits

- Thanks to the Fastfetch project for the system information tool this configuration is built on.
- Thanks to the Arch Linux community for the documentation and the packages that make this setup possible.
