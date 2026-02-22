# OpenClaw Installation Guide (Windows WSL)

A complete guide for installing OpenClaw on Windows via WSL2.

---

## Table of Contents

1. [Install WSL](#1-install-wsl)
2. [Enable systemd](#2-enable-systemd)
3. [Install OpenClaw](#3-install-openclaw)
4. [Set Up Telegram Bot](#4-set-up-telegram-bot)
5. [Troubleshooting](#5-troubleshooting)

---

## 1. Install WSL

### Run PowerShell as Administrator

1. Search for **PowerShell** in Windows search
2. Click **"Run as administrator"**

### WSL Installation Command

```powershell
wsl --install
```

> [!IMPORTANT]
> After installation completes, **you must reboot your computer**.

---

## 2. Enable systemd

### Open Ubuntu Terminal

In PowerShell:

```powershell
wsl -d Ubuntu
```

### Create systemd Configuration File

Run the following command in Ubuntu terminal:

```bash
sudo tee /etc/wsl.conf >/dev/null <<'EOF'
[boot]
systemd=true
EOF
```

### Restart WSL

Return to PowerShell and run:

```powershell
wsl --shutdown
```

### Verify

Open Ubuntu again and verify:

```bash
wsl -d Ubuntu
systemctl --user status
```

If you see `State: running`, it's successful.

---

## 3. Install OpenClaw

Run the installation script in Ubuntu terminal:

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

### Set PATH (if needed)

If you get `openclaw: command not found` error:

```bash
# Add PATH for current session
export PATH="$HOME/.local/bin:$PATH"

# Permanent configuration
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Verify Installation

```bash
openclaw --version
```

---

## 4. Set Up Telegram Bot

> [!TIP]
> Official documentation: https://docs.openclaw.ai/channels/telegram

### 4.1 Create Bot with BotFather

1. Search for [@BotFather](https://t.me/BotFather) in Telegram and start a conversation
2. Enter `/newbot` command
3. Enter bot name (e.g., `My OpenClaw Bot`)
4. Enter bot username (must end with `bot`, e.g., `myopenclaw_bot`)
5. Copy the **Bot Token** (e.g., `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`)

> [!WARNING]
> Never share your Bot Token publicly!

### 4.2 Connect Telegram in OpenClaw

```bash
openclaw gateway telegram
```

During setup, enter:
- **Bot Token**: The token you copied above
- **AI Provider**: Select the AI model to use (OpenAI, Anthropic, etc.)
- **API Key**: API key for the AI provider

### 4.3 Set Allowed Users (Optional)

To restrict bot access to specific users, in the configuration file:

```javascript
{
  channels: {
    telegram: {
      enabled: true,
      policy: "allowlist",  // "open" or "allowlist"
      allowedUsers: ["YOUR_TELEGRAM_USER_ID"]
    }
  }
}
```

> [!NOTE]
> You can get your Telegram User ID by sending a message to [@userinfobot](https://t.me/userinfobot).

### 4.4 Run the Bot

```bash
openclaw gateway start telegram
```

### 4.5 Verify Operation

1. Start the Gateway
2. Search for your bot in Telegram and start a conversation
3. Send any message to verify the response

---

## 5. Troubleshooting

### `wsl` command is not recognized

```
wsl : The term 'wsl' is not recognized as the name of a cmdlet, function, script file, or operable program.
```

#### Cause

`C:\Windows\System32` is missing from Windows PATH environment variable

#### Solution 1: Run with full path

```powershell
C:\Windows\System32\wsl.exe --install
```

#### Solution 2: Fix PATH environment variable (permanent solution)

1. **Win + R** -> `sysdm.cpl` -> Enter
2. **Advanced** tab -> Click **Environment Variables**
3. Select **Path** under **System variables** -> Click **Edit**
4. Verify the following paths exist, add them if missing:
   - `%SystemRoot%\System32`
   - `%SystemRoot%`
   - `%SystemRoot%\System32\Wbem`
5. Click **OK** and open a new PowerShell window

> [!WARNING]
> The **User variables** Path may also contain incorrect values. Delete any invalid entries like `%PATH%`, `<path-to-dir>`, `Root%\system32`.

#### Solution 3: PATH cleanup script (automatic)

```powershell
# Remove invalid entries from user PATH
$userPath = [System.Environment]::GetEnvironmentVariable('Path', 'User')
$cleanPaths = $userPath -split ';' | Where-Object {
    $_ -ne '' -and
    $_ -ne '%PATH%' -and
    $_ -ne '<path-to-dir>' -and
    $_ -notlike 'Root%*'
} | Select-Object -Unique
$newUserPath = $cleanPaths -join ';'
[System.Environment]::SetEnvironmentVariable('Path', $newUserPath, 'User')

# Apply to current session as well
$env:PATH = "C:\Windows\System32;C:\Windows;C:\Windows\System32\Wbem;$env:PATH"
```

---

### Docker Desktop is set as default distribution instead of Ubuntu

```bash
# Check distribution list
wsl --list --verbose

# Set Ubuntu as default
wsl --set-default Ubuntu
```

---

### `openclaw: command not found`

npm global bin directory is not in PATH

```bash
# Add PATH
export PATH="$HOME/.local/bin:$PATH"

# Permanent configuration
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

---

### Gateway is already running

```
Gateway failed to start: gateway already running (pid 5566)
```

This is not an error! It means the Gateway is already running in the background.

---

### Telegram bot is not responding to messages

**First, run diagnostic commands:**

```bash
openclaw doctor
openclaw channels status --probe
```

**Possible causes:**

1. **Invalid Bot Token**
   - Verify the token from BotFather or reissue with `/token` command

2. **Haven't started conversation with bot**
   - Search for the bot in Telegram and send `/start` or any message

3. **Blocked by Allowlist**
   - If `policy: "allowlist"` is set, add your ID to `allowedUsers`

4. **Gateway is not running**
   - Verify `openclaw gateway start telegram` is running

---

## Useful Commands

### WSL Related

| Command | Description |
|---------|-------------|
| `wsl -l -v` | Check installed distributions |
| `wsl -d Ubuntu` | Open Ubuntu terminal |
| `wsl --shutdown` | Shutdown WSL |
| `wsl --set-default Ubuntu` | Set default distribution |

### OpenClaw Related

| Command | Description |
|---------|-------------|
| `openclaw --version` | Check version |
| `openclaw configure` | Settings menu |
| `openclaw gateway telegram` | Telegram bot setup |
| `openclaw gateway start telegram` | Start Telegram bot |
| `openclaw doctor` | Diagnose issues |
| `openclaw onboard` | Full onboarding |

---

## Installation Completion Checklist

- [ ] WSL2 installed and rebooted
- [ ] Ubuntu installed
- [ ] systemd enabled
- [ ] OpenClaw installed
- [ ] PATH configuration verified
- [ ] Telegram bot created (BotFather)
- [ ] Telegram connected to OpenClaw
- [ ] Bot conversation tested