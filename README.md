# Broadcast Generator

> [!NOTE]
> **Low-maintenance status:** Hosted live at [broadcast.piotrunius.dev](https://broadcast.piotrunius.dev/) (the legacy `piotrunius.github.io/Broadcast-generator/` URL redirects automatically). The project is feature-complete and only receives occasional maintenance fixes.

Broadcast Generator is a static web control panel built for Roblox SCP Site Roleplay, providing a formatted site broadcast builder and an interactive SCP-914 recipe analyzer.

## Features

- **Broadcast Generator:** Supports Simple Mode for standard containment breach announcements and Advanced Mode with customizable event options.
- **SCP-914 Recipe Analyzer:** Interactive calculator sourced from the [SCP-914 Wiki](https://scpsiteroleplay.miraheze.org/wiki/SCP-914) with input/output filtering, `Tab` autocomplete, and optimal refinement paths.
- **Performance and Audio Controls:** Includes a toggleable performance mode that disables heavy animations on lower-end devices alongside UI audio toggles and FOUC prevention.

## Usage

Open the hosted application at [broadcast.piotrunius.dev](https://broadcast.piotrunius.dev/):

1. **Broadcast Generator:** Select Simple or Advanced mode, choose an SCP breach event or site lockdown status, customize the text if needed, and copy the output for in-game use.
2. **SCP-914 Recipes:** Enter an input item (and optional target output), press `Tab` to autocomplete, and press `Enter` to view refinement settings and paths.

## Local development

Clone the repository and serve the static files with any HTTP server:

```bash
git clone https://github.com/Piotrunius/Broadcast-generator.git
cd Broadcast-generator
python3 -m http.server 8000
```

Visit `http://localhost:8000` in your browser.

## Repository layout

```text
Broadcast-generator/
├── assets/
│   └── icons/          # SCP logos and icons
├── pages/
│   ├── home/           # Main control panel
│   ├── broadcast/      # Simple and Advanced broadcast pages
│   └── scp-914/        # SCP-914 recipe analyzer
├── src/
│   ├── scripts/        # Core animations/audio, broadcast, and SCP-914 logic
│   └── styles/         # Base and page-specific stylesheets
├── index.html          # Entry point (redirects to pages/home/)
└── LICENSE             # MIT License
```

## Credits

- **Project Lead:** victorbot365
- **Developer:** [@Piotrunius](https://github.com/Piotrunius)
- **Community:** SCP Site Roleplay Community

> [!NOTE]
> This tool is fan-made and is not officially affiliated with the SCP Foundation or Roblox SCP Site Roleplay. SCP-related content is based on works shared under Creative Commons.

See [SECURITY.md](.github/SECURITY.md) for reporting vulnerabilities on the hosted site.

## License

Broadcast Generator is maintained by victorbot365 and [@Piotrunius](https://github.com/Piotrunius) under the [MIT License](LICENSE).
