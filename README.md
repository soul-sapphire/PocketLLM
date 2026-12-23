\# PocketLLM



\*\*PocketLLM\*\* is a portable, offline-ready AI setup that lets you run local language models directly from a USB drive or local folder—no cloud account or constant internet connection required after setup.



\## Features

\* \*\*Portable \& Offline:\*\* Runs locally from a folder or USB drive (8 GB minimum, 16 GB recommended).

\* \*\*Cross-Platform Support:\*\* Includes install, start, and uninstall scripts for \*\*Windows\*\*, \*\*Mac\*\*, \*\*Linux\*\*, and \*\*Android\*\*.

\* \*\*Curated Model Menu:\*\* Choose from preset standard and uncensored models during setup, or bring your own \*\*HuggingFace GGUF\*\* model.

\* \*\*Built-in Fast Chat UI:\*\* Comes with a lightweight local web interface (`FastChatUI.html` + `chat\_server.py`).



\## Included Preset Models

During setup, you can pick one or more of the following models (or add a custom GGUF URL):

1\. \*\*Liquid AI LFM2.5 230M\*\* (\~0.15 GB) — `\[STANDARD]` Super lightweight \& ultra fast

2\. \*\*Gemma 2 2B Abliterated\*\* (\~1.6 GB) — `\[UNCENSORED]` Recommended for most users, blazing fast

3\. \*\*Gemma 4 E4B Ultra Uncensored Heretic\*\* (\~5.34 GB) — `\[UNCENSORED]`

4\. \*\*Qwen 3.5 9B Uncensored Aggressive\*\* (\~5.2 GB) — `\[UNCENSORED]`

5\. \*\*NemoMix Unleashed 12B\*\* (\~7.0 GB) — `\[UNCENSORED]` Heavyweight

6\. \*\*Dolphin 2.9 Llama 3 8B\*\* (\~4.9 GB) — `\[UNCENSORED]`

7\. \*\*Phi-3.5 Mini 3.8B\*\* (\~2.2 GB) — `\[STANDARD]` Lightweight

\* \*\*\[C] Custom:\*\* Enter your own HuggingFace GGUF URL.



\## Quick Start



\### Windows

1\. Clone or download this repository into a folder without spaces if possible (e.g., `C:\\PocketLLM`).

2\. Open the `Windows` folder and run `install.bat`.

3\. Follow the prompts to pick the model(s) you want to download.

4\. Once setup finishes, run `start-fast-chat.bat` to launch the local chat interface.



\### macOS

\* Open the `Mac` folder and run `install.command`, then `start.command`.



\### Linux \& Android

\* Open the `Linux` or `Android` folder and run `install.sh`, then `start.sh`.



\## Project Structure

\* `Android/`, `Linux/`, `Mac/`, `Windows/` — Platform-specific install, start, and uninstall scripts

\* `Shared/FastChatUI.html` \& `Shared/chat\_server.py` — Local web chat UI and backend server

\* `Shared/config/models.json` — Model preset definitions

\* `Shared/scripts/` — Helper scripts for config querying, UI assets, and cleanup



\## License \& Attribution

This repository is licensed under the \*\*MIT License\*\* (see the `LICENSE` file).  

Originally based on \*\*PortableLM\*\* / \*\*PrivateOnPremPortableLM\*\* — Copyright (c) 2026 Mohd Abuzar.

