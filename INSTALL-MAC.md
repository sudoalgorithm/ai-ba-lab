# Install Presidio on a Mac

About 20 minutes, mostly one download. You don't need to install Python. Masking runs on your laptop and sends your text nowhere.

**1. Open Terminal** (Cmd + Space, type `Terminal`).

**2. Install uv**, which downloads Python and Presidio for you:

```bash
brew install uv
```

No Homebrew? Use `curl -LsSf https://astral.sh/uv/install.sh | sh`

Close Terminal, open it again, and check: `uv --version`

**3. Get the lab.** On the GitHub page click **Code → Download ZIP** and unzip it into `Documents`. Or use `git clone` with the address under the **Code** button.

**4. Open the lab folder in VS Code** (File → Open Folder; choose the folder that contains `LAB.md`). Then open Terminal → New Terminal.

**5. First run.** It downloads about 600 MB and takes 3 to 10 minutes. Later runs take a few seconds.

```bash
uv run governance/presidio/mask.py scenarios/demotel-complaints/stakeholder-notes.md
```

**It works if** you see labels such as `<PERSON>`, `<GCC_PHONE>` and `<IBAN_CODE>`.

## Problems

| Problem | Fix |
| --- | --- |
| `uv: command not found` | Close and reopen Terminal and VS Code |
| `No such file or directory` | Open the folder that contains `LAB.md` |
| Download times out | Ask IT for the proxy, then `export HTTPS_PROXY=http://proxy:port`. IT may need to allow github.com and pypi.org |
| `No interpreter found for Python` | `uv python install 3.12`, then run again |

Next: [the lab](LAB.md)
