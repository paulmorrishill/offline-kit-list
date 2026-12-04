# START HERE

This guide shows how to use the kit with no internet, after you download the files in `DOWNLOAD_LIST.md`.

Paths below use `D:\offline-kit`. If the kit is on another drive, change the letter.

## Safety rules

- **WARNING: Never eat a foraged plant or fungus on an AI model's identification alone.** The vision model and the chat models make confident mistakes. Hemlock water dropwort, death cap and destroying angel kill. Use a printed field guide (see `BUY_LIST.md`) and a person with experience. If there is any doubt, do not eat it. The kit has no reliable free UK guide to dangerous lookalikes, so buy the books.
- **WARNING: AI models are not doctors.** Use `medical\` books first. Call 999 or 112 if the phone network works.
- **WARNING: Transmitting on amateur radio bands needs an Ofcom amateur licence.** Receiving needs no licence. PMR446 and UK CB are licence-free when the radio is type-approved. In a real emergency that threatens life, the law gives more room, but do not plan on it. See `comms\`.
- **WARNING: Run generators outdoors only.** Carbon monoxide kills. Never connect a generator to house wiring without a proper changeover switch: it can kill people working on the grid.
- **WARNING: Follow the USDA canning guide exactly.** Botulism has no taste or smell. Old books in `homestead\food\` are history, and two are marked unsafe: `save-it-for-winter-1918.pdf` for canning and `british-edible-fungi-cooke-1891.pdf` for fungi.

## 1. What each folder has

| Folder | Contents |
| --- | --- |
| `models\` | AI model files |
| `apps\` | llama.cpp (ready to run), Ollama zip, Open WebUI source and wheels |
| `installers\` | LM Studio, Ollama, NVIDIA driver 621.14, Python 3.12.10, Rust |
| `knowledge\` | Kiwix readers, ZIM libraries (Wikipedia, WikiMed, Stack Exchange, survival), maps |
| `manuals\` | Army survival and first aid, water purification, USDA canning |
| `medical\` | Hesperian book chapters, WHO, ICRC, veterinary guides |
| `equipment\` | General electrical, engine, welding and plumbing guides. Add the manuals, software and firmware for your own equipment |
| `homestead\water\` | Water treatment, filters, rainwater, sanitation, private supply guidance |
| `homestead\food\` | Growing, livestock, bees, preservation, food storage |
| `comms\` | Ofcom rules, radio study material, radio software, Meshtastic |
| `uk-reference\` | OS maps, legislation, government emergency guidance, astronomy, tides, navigation |
| `software\` | Linux images, Ventoy, rescue tools, portable apps, maker software, Home Assistant. Add the drivers for your own PC |
| `education\` | Kiwix learning libraries, TED, audiobooks, music |
| `dev\` | Python, Node, Go, VS Code, Git, Build Tools layout, offline packages, documentation |

Other files: `DOWNLOAD_LIST.md` (every file, source and SHA256), `BUY_LIST.md`, `PHYSICAL_CHECKLIST.md`, `BACKUP_PLAN.md`.

## 2. Use the AI models

Unzip llama.cpp from `apps\llama.cpp\`. Start one model with `llama-server`, then open http://127.0.0.1:8080 in a web browser:

```
llama-server.exe -m D:\offline-kit\models\<folder>\<file>.gguf --port 8080
```

| Model | Use it for |
| --- | --- |
| gpt-oss-120b | Main general knowledge. Slowest |
| gpt-oss-20b | Fast fallback |
| qwen3-coder-30b | Coding |
| qwen3-coder-next | Harder coding. Slower |
| qwen3-vl-8b | Photos. Also needs its `mmproj` file, with `--mmproj` |
| embedding | Document search for Open WebUI. No chat. Add `--embedding` |

Run one chat model at a time. The large models need a lot of RAM and a strong GPU. If the GPU runs out of memory, use `--n-cpu-moe` to keep more layers in RAM, or a smaller context with `-c`.

## 3. Read the offline libraries (Kiwix)

1. Open `knowledge\kiwix\kiwix-desktop\` and double-click `kiwix-desktop.exe`.
2. Open the library settings and add these folders: `knowledge\zim`, `education\zim`, `education\kiwix`, `dev\docs\devdocs-zim`.
3. If folders cannot be added, use File > Open and choose a `.zim` file.

To share the libraries with other devices on a home network, use `kiwix-serve.exe` from `knowledge\kiwix\`:

```
kiwix-serve.exe --port 8090 D:\offline-kit\knowledge\zim\wikipedia_en_all_maxi_2026-08.zim
```

Then open http://127.0.0.1:8090. Add more `.zim` paths to the same command.

## 4. Use the maps

- Install `knowledge\maps\GPXSee-16.19_x64.exe`, then open `knowledge\maps\mapsforge\great-britain.map`.
- OS mapping is in `uk-reference\os\`. Install QGIS from `uk-reference\` and add the `.gpkg` files as layers.
- `knowledge\maps\osm-raw\great-britain-latest.osm.pbf` is the raw OpenStreetMap data for tools that need it.

## 5. Install anything later

- **Windows programs:** double-click the saved `.exe` or `.msi` in `installers\`, `software\` or `comms\software\`.
- **Python, no install:** unzip `dev\python\python-3.12.10-embed-amd64.zip`. For normal use with pip, install `installers\python-3.12.10-amd64.exe`.
- **Python packages, offline:**

  ```
  python -m pip install --no-index --find-links D:\offline-kit\dev\python\wheels numpy pandas requests flask fastapi sqlalchemy pytest jupyter matplotlib
  ```

- **Node.js:** unzip `dev\node\node-v26.13.0-win-x64.zip`. Then, in a folder with a `package.json` whose packages are in the cache, run:

  ```
  npm install --offline --cache D:\offline-kit\dev\node\npm-cache
  ```

- **Go:** unzip `dev\go\go1.27.3.windows-amd64.zip`.
- **Rust:** install Build Tools first, then `installers\rust-1.99.1-x86_64-pc-windows-msvc.msi`.
- **Visual Studio Build Tools:** run this:

  ```
  D:\offline-kit\dev\vs-buildtools\layout\vs_BuildTools.exe --noweb --add Microsoft.VisualStudio.Workload.VCTools --add Microsoft.VisualStudio.Component.Windows11SDK.28000 --includeRecommended
  ```

- **VS Code:** unzip `dev\vscode\VSCode-win32-x64-1.145.2.zip`. Make an empty folder named `data` beside `Code.exe`: this makes it portable. Add extensions with Extensions > ... > Install from VSIX, from `dev\vscode\extensions\`.
- **PortableGit:** double-click `dev\git\PortableGit-2.56.0.4-64-bit.7z.exe` and choose a folder.
- **Boot USB:** unzip Ventoy from `software\os\`, install it to a USB stick, and copy the `.iso` files to the stick.

## 6. Set up Open WebUI offline

Open WebUI needs Python 3.11 or 3.12. Install `installers\python-3.12.10-amd64.exe` first. Then open Command Prompt:

```
py -3.12 -m venv D:\offline-kit\apps\open-webui\venv
D:\offline-kit\apps\open-webui\venv\Scripts\activate
pip install --no-index --find-links D:\offline-kit\apps\open-webui\wheels open-webui==0.13.0
set OFFLINE_MODE=true
set HF_HUB_OFFLINE=1
open-webui serve --port 3000
```

Open http://127.0.0.1:3000 and create the local admin user. Start a model. In Admin Settings > Connections, add an OpenAI connection with the model's address plus `/v1`, for example `http://127.0.0.1:8080/v1`, and any text as the key.

For document search, start the embedding model with `--port 8085`. In Admin Settings > Documents, choose the OpenAI embedding engine, with `http://127.0.0.1:8085/v1`. To restart Open WebUI later, run the `activate` line, the two `set` lines and the `serve` line.

## 7. Check the kit is not damaged

Run this in PowerShell and compare the result with the SHA256 in `DOWNLOAD_LIST.md`:

```powershell
Get-FileHash D:\offline-kit\path\to\file -Algorithm SHA256
```

## 8. Your own records

- Write a medical information sheet for each person.
- Keep scans of your documents in an encrypted VeraCrypt container.
- Follow `BACKUP_PLAN.md` to make two more copies.
