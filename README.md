# Student Verification Bot for Telegram

**[فارسی](README.fa.md)**

A Telegram bot for university groups. Students cannot write in the group until they register their student ID. The ID must be on the list of active students, and each ID can be linked to only one Telegram account. The bot's messages are in Persian.

**Quick install on Ubuntu:**

```bash
curl -fsSL https://raw.githubusercontent.com/amor7/university-group-bot/main/install.sh | sudo bash
```

## Contents

- [Features](#features)
- [Before you install](#before-you-install)
- [Option 1: Ubuntu server (recommended)](#option-1-ubuntu-server-recommended)
- [Option 2: Windows](#option-2-windows)
- [Option 3: Docker](#option-3-docker)
- [Option 4: Hosting services](#option-4-hosting-services)
- [Using a proxy](#using-a-proxy)
- [Settings (.env)](#settings-env)
- [First steps](#first-steps)
- [Admin commands](#admin-commands)
- [How a student registers](#how-a-student-registers)
- [Backups and logs](#backups-and-logs)
- [Troubleshooting](#troubleshooting)
- [Development and tests](#development-and-tests)
- [Limitations](#limitations)

## Features

- Deletes messages from unregistered users, blocks them from writing and sends them to the bot's private chat with a button.
- In the private chat, the student only sends their **student ID**. Persian digits work too.
- Saves the Telegram ID and username of each student with their student ID.
- If the ID is not on the list, shows a contact message that you can change.
- After 5 wrong attempts, locks the user for 60 minutes and tells the admins.
- **Automatic removal is optional and off by default.** Unregistered users stay in the group but cannot write. If an admin turns it on with `/set_deadline`, members who do not register in time are removed. They can join again.
- Admins manage everything in the bot's private chat:
  - import the student list from Excel or CSV
  - add and remove IDs
  - get Excel exports, statistics and backups
  - link or unlink an ID by hand
  - change the settings
- Reports every registration and lock to the admins or to a separate group.
- Can approve group join requests after registration (optional).
- Makes daily backups, rotates its logs and starts again after a reboot.

## Before you install

### 1. Create the bot

1. Message **[@BotFather](https://t.me/BotFather)** on Telegram and send `/newbot`.
2. Choose a name and a username. Keep the **token** private. It looks like `123456789:AAH...`.

### 2. Prepare the group

1. The group must be a **supergroup**, because the bot cannot restrict members in a basic group. It is a supergroup if any of these is true:
   - its ID starts with `-100`
   - it is public
   - **Chat history for new members** is set to **Visible**. If it is not, set it to Visible and Telegram converts the group automatically.
2. Add the bot to the group as an **admin** with these permissions:
   - **Delete messages**
   - **Ban users**, to restrict members
   - **Invite users via link**, to approve join requests

### 3. Find the IDs

- **Your own ID (main admin):** message [@userinfobot](https://t.me/userinfobot).
- **Group ID:** add [@RawDataBot](https://t.me/RawDataBot) to the group for a moment. The number after `"chat": {"id":` is the group ID and starts with `-100`. Then remove that bot.

Have three things ready: the **token**, **your ID** and the **group ID**.

## Option 1: Ubuntu server (recommended)

Works on Ubuntu 22.04 or 24.04 and Debian 12, with root or sudo access.

```bash
curl -fsSL https://raw.githubusercontent.com/amor7/university-group-bot/main/install.sh | sudo bash
```

The script:

1. installs Python, venv and git
2. puts the code in `/opt/student-bot` and installs the libraries
3. asks for the token, admin ID, group ID, contact text and an optional proxy, and creates `.env`
4. creates a systemd service that starts after a reboot and restarts the bot 10 seconds after a crash
5. adds the `student-bot` management command

The bot runs as a separate `studentbot` user, and only that user can read `.env`.

### Management

| Command | What it does |
|---|---|
| `student-bot status` | Shows the bot's status |
| `student-bot logs` | Shows the last 100 log lines (`student-bot logs 500` for more) |
| `student-bot follow` | Shows the live log (Ctrl+C to exit) |
| `student-bot restart` | Restarts the bot |
| `student-bot stop` / `start` | Stops or starts the bot |
| `student-bot config` | Opens `.env` in nano, then restarts the bot |
| `student-bot update` | Updates to the latest version on GitHub |
| `student-bot backups` | Lists the backups |

An update does not change `.env`, the database or the backups.

### Uninstall

> These commands also delete the database and the backups. If you need them, first copy `/opt/student-bot/bot.db` and the `backups` folder.

```bash
sudo systemctl disable --now student-bot
```

```bash
sudo rm -rf /etc/systemd/system/student-bot.service /usr/local/bin/student-bot /opt/student-bot
```

### Manual install

```bash
sudo apt install -y python3 python3-venv git
git clone https://github.com/amor7/university-group-bot.git student-bot && cd student-bot
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
cp .env.example .env && nano .env
.venv/bin/python -m bot.main
```

To keep the bot running, create a service file like the one in step `5/6` of `install.sh`.

## Option 2: Windows

Works on Windows 10 and 11, and on Windows Server 2016 and later.

1. Install Python 3.10 or later from [python.org](https://www.python.org/downloads/) and tick **Add python.exe to PATH**. Or run this in PowerShell:

```powershell
winget install -e --id Python.Python.3.12
```

2. Get the code with git, or use **Code → Download ZIP** on GitHub and extract it to `C:\student-bot`:

```powershell
git clone https://github.com/amor7/university-group-bot.git C:\student-bot
```

3. Open **PowerShell as administrator** and run:

```powershell
cd C:\student-bot
```

```powershell
powershell -ExecutionPolicy Bypass -File .\install_windows.ps1
```

The script installs the libraries, asks for the settings and creates `.env`, which only Administrators and SYSTEM can read. It also creates a **StudentBot** task that runs under the SYSTEM account when Windows starts, even if nobody is logged in. After a crash, the bot restarts in 10 seconds.

### Management on Windows

| Task | Command (PowerShell as administrator) |
|---|---|
| See the log | `Get-Content C:\student-bot\logs\bot.log -Tail 50 -Wait` (startup errors are in `logs\stdout.log`) |
| Stop | `Stop-ScheduledTask StudentBot`, then end the python process |
| Start | `Start-ScheduledTask StudentBot` |
| Change settings | `notepad C:\student-bot\.env`, then run the install script again |
| Update | `git pull`, then run the install script again |
| Remove the task | `powershell -ExecutionPolicy Bypass -File .\install_windows.ps1 -Uninstall` |

For a quick test without the task, run `python -m bot.main`. The bot stops when you close the window.

## Option 3: Docker

```bash
git clone https://github.com/amor7/university-group-bot.git student-bot && cd student-bot
cp .env.example .env && nano .env
docker compose up -d --build
```

The bot starts again after a reboot or a crash. The database and backups are kept in `data/`, and the logs in `logs/`.

| Task | Command |
|---|---|
| See the log | `docker compose logs -f` |
| Restart | `docker compose restart` |
| Update | `git pull && docker compose up -d --build` |

## Option 4: Hosting services

The bot must be **always on**, because it keeps asking Telegram for new messages (long polling).

### Services that run Docker (recommended)

Examples are Railway, Render (as a Background Worker), Fly.io and Liara.

1. Connect the repository to the service, or upload it with the service's CLI.
2. Choose **Docker** or **Worker** as the app type. No port or domain is needed.
3. Set `BOT_TOKEN`, `ADMIN_IDS` and `GROUP_ID` as environment variables. `DEFAULT_CONTACT` and `PROXY_URL` are optional.
4. Attach a **persistent disk or volume** at `/app/data`. **Without it, every deploy deletes the database and all registrations.**
5. Run only **one** instance. Two instances with the same token conflict with each other.

### Shared hosting (cPanel / DirectAdmin)

Most shared hosts stop always-on programs after a while. If yours has **SSH** and **Python 3.10 or later**, this may work, but it is not guaranteed:

```bash
cd ~ && git clone https://github.com/amor7/university-group-bot.git student-bot && cd student-bot
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
cp .env.example .env && nano .env
bash hosting/keepalive.sh
```

Then add this job in **Cron Jobs**. It starts the bot again if it was stopped:

```
*/5 * * * * /bin/bash $HOME/student-bot/hosting/keepalive.sh >/dev/null 2>&1
```

If the host keeps stopping the bot, use a small VPS or a Docker service.

## Using a proxy

If your server cannot reach `api.telegram.org`, for example in Iran, the log shows connection or timeout errors. Use a server in another country (recommended), or set an HTTP or SOCKS5 proxy in `.env`:

```
PROXY_URL=socks5://127.0.0.1:1080
```

Accepted forms are `http://host:port`, `socks5://host:port` and `socks5://user:pass@host:port`.

With **Docker**, if the proxy runs on the same server, write `host.docker.internal` instead of `127.0.0.1`.

## Settings (.env)

The install scripts create this file. For a manual install, copy `.env.example` to `.env`. **Never publish your `.env` file.**

| Variable | Required | Description |
|---|---|---|
| `BOT_TOKEN` | Yes | Token from BotFather |
| `ADMIN_IDS` | Yes | IDs of the main admins, separated by commas, such as `123456789,987654321`. Only they can add or remove admins. Warnings and reports go to them. |
| `GROUP_ID` | Yes | Supergroup ID, such as `-1001234567890` |
| `DB_PATH` | No | Database path. The default is `bot.db` in the project folder. |
| `DEFAULT_CONTACT` | No | Contact text for students whose ID was not found, such as `@edu_office`. You can change it later with `/set_contact`. |
| `PROXY_URL` | No | Proxy for reaching Telegram |

Restart the bot after you change `.env`.

## First steps

1. Open the bot in Telegram and send `/start`, then `/help`. You should see the admin help.
2. **Import the list:** send the Excel file to the bot's private chat. The bot shows a preview. Tap **«➕ افزودن به لیست»** (Add to list).
   - The student ID column is required, and the name column is optional.
   - The bot finds the columns by the Persian titles in the first row. Without a title row, it reads the first column as the ID.
   - An ID has 6 to 15 digits and nothing else.
   - To keep leading zeros, set the column format to **Text** in Excel.
3. Set the contact text with `/set_contact`.
4. Test it with another account: write in the group, tap the button and send an ID to the bot.
5. Post a notice in the group that asks current members to register.

A full admin guide with examples, in Persian, is in [`docs/admin-guide.html`](docs/admin-guide.html). Download the file and open it in a browser.

## Admin commands

All commands work **only in the bot's private chat** and only for admins, except that `/set_report` can also be sent in the admin group.

| Command | What it does | Example |
|---|---|---|
| Send a file | Imports Excel or CSV: preview, then add or replace | |
| `/add` | Adds IDs, separated by spaces, or one "ID name" per line | `/add 4001112223 4001112224` |
| `/remove` | Removes an ID and restricts the student who used it | `/remove 4001112223` |
| `/clear_list` | Clears the whole list, after a second confirmation and a backup | |
| `/export` | Excel export of all students and of those not registered | |
| `/backup` | Sends you the database backup | |
| `/whois` | Looks up an ID, username or Telegram ID | `/whois 4001112223` |
| `/unbind` | Unlinks an ID from its current account | `/unbind 4001112223` |
| `/verify_user` | Links an account to an ID by hand | `/verify_user 123456789 4001112223` |
| `/unlock` | Unlocks a user after too many attempts | `/unlock 123456789` |
| `/stats` | Registration statistics | |
| `/settings` | Shows the settings | |
| `/set_contact` | Sets the contact text (`reset` for the default) | `/set_contact ...` |
| `/set_deadline` | Automatic removal: 1 to 720 hours turns it on after a confirmation, `0` turns it off | `/set_deadline 48` |
| `/set_attempts` | Attempts before a lock, and the lock time in minutes | `/set_attempts 5 60` |
| `/set_report` | Where reports go: send it in the admin group, or use `off` | `/set_report off` |
| `/admins` | Lists the admins | |
| `/add_admin` / `/remove_admin` | Adds or removes an admin (main admins only) | `/add_admin 123456789` |
| `/logs` | Recent admin actions (20 by default, up to 100) | `/logs 50` |

**Add or replace?** Adding only adds new IDs. Replacing swaps the whole list for the file: IDs that are not in the file are removed and their owners are restricted. A backup is made first. Use it for a new term's list.

## How a student registers

1. The student joins or writes in the group. The message is deleted and a registration button appears. The help message disappears after 3 minutes.
2. They tap the button and send their student ID in the bot's private chat.
3. If the ID is on the list and free, they are registered and can write in the group. The admins get a report.
4. Otherwise, the bot explains the problem: the ID was not found, it belongs to another account, its format is wrong, or there were too many attempts.

Group admins, and messages sent in the name of the group or its linked channel, are exempt.

## Backups and logs

- Backups are saved in `backups/` next to the database, or in `data/backups/` with Docker.
- A backup is made when the bot starts, every 24 hours, and before the list is replaced or cleared. The last 30 are kept. **Keep some copies outside the server too.**
- **To restore:** stop the bot, put the backup file in place of `bot.db` and start the bot again.
- Logs are in `logs/bot.log`, in up to 5 rotating files of 5 MB. They contain IDs, not message texts.

## Troubleshooting

| Problem | Solution |
|---|---|
| `Config error: BOT_TOKEN is not set` | `.env` is missing or the token is empty. |
| `GROUP_ID must be an integer` | Write only the number, such as `GROUP_ID=-1001234567890`. |
| The bot cannot connect or times out | The server cannot reach Telegram. Use another server or set `PROXY_URL`. |
| `Conflict: terminated by other getUpdates request` | The bot is also running somewhere else with the same token. Keep only one running. |
| Messages are not deleted, or users are not restricted | The bot is not an admin, lacks the "Delete messages" or "Ban users" permission, or the group is not a supergroup. The bot warns the main admins about this. |
| Admin commands do not work | Use them in the private chat. Your ID must be in `ADMIN_IDS` or added with `/add_admin`. |
| A registered student cannot write | They should send `/start` to the bot again. If they are banned, a group admin must unban them. |

## Development and tests

```bash
python -m venv .venv
.venv/bin/pip install -r requirements-dev.txt        # Windows: .venv\Scripts\pip ...
.venv/bin/python -m pytest -q -p no:anyio
```

The tests do not need access to Telegram.

- `bot/handlers/`: commands and events
- `bot/repo.py`: database
- `bot/verify.py` and `bot/gate.py`: main logic
- `bot/texts.py`: all Persian texts

## Limitations

- **Silent existing members are not detected.** Telegram does not give bots the full member list, so a member who never writes stays unregistered. Post a notice in the group.
- **Student IDs can be guessed.** They are sequential, and the bot asks for nothing else. The lock after wrong attempts, the report for every registration and `/unbind` reduce this risk.
- Only one group is supported.
- Test the bot in a trial group before you use it for real.
