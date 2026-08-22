# Tsundoku - PSP Manga Reader

**Tsundoku** is a high-performance, open-source manga reader (CBZ format) developed natively for the Sony PlayStation Portable (PSP).

The name comes from the Japanese concept "Tsundoku" (the act of acquiring reading materials and letting them stack up), fitting for any enthusiast who loves collecting and reading manga on the go.

## Features

- **CBZ Support:** Seamlessly load your manga collections.
- **Optimized Viewing:** Multiple modes (*Fit Width*, *Fit Screen*, *Rotate 90°*).
- **Multi-language UI:** English and Brazilian Portuguese, switchable from the settings menu and remembered between sessions.
- **Disk-based Thumbnail Cache:** Instant library loading after the initial scan.
- **Modern Interface:** Aesthetic inspired by classic homebrew, with a real-time status bar (Clock & Battery).
- **Advanced Reading Tools:**
    - **Magnifier Lens:** Toggleable 1.25x / 1.75x zoom.
    - **Auto-Crop:** Automatically handles image margins for full-screen focus.
    - **Last Read:** Automatically saves and resumes your last position.
- **Memory Optimized:** Native sub-sampling decoding to handle high-res images without hitting PSP RAM limits.

## Controls

### Library Screen

| Button | Action |
| :--- | :--- |
| **D-PAD / ANALOG** | Navigate library |
| **✕ (CROSS)** | Open series/volume |
| **□ (SQUARE)** | Toggle view (Grid/List) |
| **SELECT** | Scan/Refresh library |
| **○ (CIRCLE)** | Resume last read manga |

### Manga Reader

| Button | Action |
| :--- | :--- |
| **ANALOG** | 2D Pan (Magnifier) / Smooth Scroll |
| **D-PAD** | Fast scroll |
| **L / R** | Prev / Next page |
| **□ (SQUARE)** | Toggle Magnifier Lens |
| **○ (CIRCLE)** | Cycle view mode (Fit Width/Screen/Rotate) |
| **△ (TRIANGLE)** | Close manga & Back to library |
| **START** | Settings menu |
| **SELECT** | Toggle Help menu |

> **Note:** page direction follows the **Direction** setting. In *Manga (R→L)*, **L** advances and **R** goes back; in *Western (L→R)* it is reversed.

### Settings (START)

Navigate with the D-pad, change values with **LEFT/RIGHT**.

| Option | Values |
| :--- | :--- |
| **View Mode** | Fit Width / Fit Screen / Rotate 90 |
| **Background** | Auto Detect / Force Black / Force White |
| **Direction** | Manga (R→L) / Western (L→R) |
| **Auto-Crop** | Enabled / Disabled |
| **Language** | English / Português |

Language is written to `settings.dat` in the application folder as soon as it changes, so it survives a restart.

## Installation

1. Download the latest `EBOOT.PBP` from the [Releases](https://github.com/hash-asterisk/tsundoku-psp/releases) page.
2. Connect your PSP to your computer.
3. Place the `Tsundoku` folder into `ms0:/PSP/GAME/`.
4. Create a `mangas` folder inside the `Tsundoku` folder and place your `.cbz` files there (each series in its own subfolder).
5. Launch from the PSP XMB.

## Building from Source

If you are a developer and want to build it yourself:

1. Ensure you have [PSPSDK](https://pspdev.github.io/) installed.
2. Clone the repo: `git clone https://github.com/hash-asterisk/tsundoku-psp.git`
3. Run `make clean && make`.

## How to Set Up Your Collection

Organize your folders as follows within the application directory:

```
/PSP/GAME/Tsundoku/
├── EBOOT.PBP
├── mangas/
│   ├── Naruto/
│   │   ├── cover.jpg      <-- Thumbnail/Cover (1:1.42 aspect ratio recommended)
│   │   ├── Vol01.cbz
│   │   └── Vol02.cbz
│   └── OnePiece/
│       ├── cover.png     <-- Thumbnail/Cover
│       └── Vol01.cbz
```

## Adding a Language

UI strings live in a single `strings[LANG_COUNT][STR_COUNT]` table in `main.c`, indexed by a `STR_*` enum. To add a language:

1. Add an entry to the `Language` enum.
2. Copy the `[LANG_PT_BR]` block and translate the values.
3. Add any accented glyphs your language needs to `font8x8_latin1[]`, which is keyed by Unicode codepoint.

No rendering code needs to change. Missing entries fall back to English rather than breaking, so a translation can lag behind without causing problems.

Latin-script languages are supported. Scripts outside Latin-1 (Cyrillic, Japanese, Korean, Arabic) would need a different font and, for right-to-left scripts, layout work.

## Contributing

Contributions are welcome! Feel free to open an Issue or submit a Pull Request.

## License

Distributed under the MIT License.
