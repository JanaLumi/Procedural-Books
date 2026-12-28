## Prompt

Reset to the chapter execution spec. Work on ONE subchapter at a time (x.1, x.2, x.3, x.4, etc.) and do not draft later sections unless asked.

Treat the reader as a GUI-only beginner with zero terminal assumptions—write like a low-margin Lego build manual:
- State **Precondition**, **Exact Input**, **Actions**, and **Guard / Expected Output**.
- No skipped hops, no implied commands, no vague fallbacks ("open an editor" is invalid without exact commands or click paths).
- Use a single workspace folder: `Python_Intro` (`$HOME/Python_Intro` or `%USERPROFILE%\Python_Intro`). Do not create per-chapter subfolders.
- Label every platform explicitly: **Apple (macOS)**, **Linux**, **Microsoft Windows — PowerShell**, and **Microsoft Windows — DOS / Command Prompt (`cmd.exe`)**. And use accordions in markdown for each operating system if there are multi-steps.
- Check Python versions from any directory first (`python3 --version` on Apple/Linux; `py --version` on Windows); only change into `Python_Intro` when writing or running scripts.
- Include deterministic file-creation commands (UTF-8, no BOM, no hidden `.txt` suffixes) plus one install path and one built-in fallback per OS.
- Use UK/Commonwealth spelling, metric units, and EUR for any local pricing.
- Keep numbering sequential and avoid `<details>` accordions unless explicitly requested.
