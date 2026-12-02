# Install Presidio on Windows

For Windows 10 and 11. About 20 minutes, mostly one download. You normally don't need admin rights or Python. Masking runs on your laptop and sends your text nowhere.

**1. Open PowerShell** (Start, type `PowerShell`). Don't choose "Run as administrator".

**2. Install uv**, which downloads Python and Presidio for you:

```powershell
winget install --id=astral-sh.uv -e
```

If winget is blocked, and your IT policy allows it:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Close PowerShell, open a new window, and check: `uv --version`

**3. Get the lab.** On the GitHub page click **Code → Download ZIP**. Right-click the ZIP, choose **Extract All**, and extract to `Documents`. Or use `git clone` with the address under the **Code** button.

**4. Open the lab folder in VS Code** (File → Open Folder; choose the folder that contains `LAB.md`). Then open Terminal → New Terminal.

**5. Turn on UTF-8**, so Arabic text works. Do this in each new terminal:

```powershell
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
$env:PYTHONUTF8 = "1"
```

**6. First run.** It downloads about 600 MB and takes 3 to 10 minutes. Later runs take a few seconds.

```powershell
uv run governance/presidio/mask.py scenarios/demotel-complaints/stakeholder-notes.md
```

**It works if** you see labels such as `<PERSON>`, `<GCC_PHONE>` and `<IBAN_CODE>`.

## Problems

| Problem | Fix |
| --- | --- |
| `uv is not recognized` | Close **all** PowerShell and VS Code windows and reopen. Still failing: sign out of Windows and back in |
| `No such file or directory` | Open the folder that contains `LAB.md`. Extract All sometimes creates a folder inside a folder |
| Download times out | Ask IT for the proxy, then `$env:HTTPS_PROXY = "http://proxy:port"`. IT may need to allow github.com and pypi.org |
| Certificate errors | `$env:UV_NATIVE_TLS = "true"`, then run again |
| Arabic shows as `????` or a `Unicode...Error` | Repeat step 5 |
| `No interpreter found for Python` | `uv python install 3.12`, then run again |

Next: [the lab](LAB.md)
