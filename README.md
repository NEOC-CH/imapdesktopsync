# IMAP Desktop Sync

![Desktop IMAP Sync Logo](images/desktop_imap_sync_logo.png)

A small Tkinter desktop tool to **migrate and synchronize IMAP mailboxes** from one
server to another — mailbox by mailbox, including subfolders. It is written in pure
Python standard library: **no third-party packages, no `requirements.txt`, no build
step**. The transfer is done natively through Python's `imaplib`; the external Perl
`imapsync` is **not** required.

## Why this tool exists

At BABS NEOC / NAZ we had to migrate users' mailboxes from a **CommuniGate** IMAP
server to a **Dovecot** IMAP server. The goal was that **every user can migrate their
own mail**, without the operations team ever handling anyone's credentials.

A central, admin-driven migration would have been problematic. IMAP synchronization has
to *log in* to both the old and the new server — but a mail system only stores a
**password hash**, never the password itself, and you cannot authenticate with a hash.
To migrate an account centrally, we would have had to, for every single user:

1. temporarily **reset** the account password to a value we control,
2. run the synchronization with that value, and
3. **restore** the original password hash afterwards.

Apart from being operationally heavy and error-prone, that workflow could leave users
with the impression that administrators **know or handle their personal password** —
which undermines trust and inevitably raises questions.

Making it a **self-service** tool removes that entirely: each user runs the application
on their own machine and authenticates to **both** servers themselves. The credentials
never leave the user's computer, and the operations team never needs to know any user's
password. Anyone who wants to migrate simply does it with this tool.

## Features

- Connection test for source, target, or both (with a mailbox tree and message counts).
- Sync mailboxes including subfolders (source → target).
- Bidirectional sync (source → target, then target → source).
- Automatically create missing folders on the target (configurable).
- Exclude folders from the sync (comma-separated list).
- Open the source mailbox read-only (recommended).
- Skip duplicates by `Message-ID`.
- Date filters: only messages on/after a date and/or before a date.
- Maximum message size: skip messages above a configurable limit (MB).
- Flag filter: sync all, only read, or only unread messages.
- Optionally align the flags of already-existing target messages with the source.
- Move after sync: move copied source messages into an archive folder instead of deleting.
- Delete after sync (source): remove copied messages and now-empty folders from the source.
- Delete before sync (target): wipe the target completely before syncing.
- Progress bar + counter, and a detailed report after completion.
- Log view in the UI and export to a text file; daily rotating log file under `~/imapsync/`.
- Confirmation prompts before destructive operations.
- Detection of open IMAP connections (e.g. Thunderbird) before sync/wipe, with a warning.
- SSL/TLS with optional certificate / hostname verification.
- Admin mode (`--admin`): status overview, settings, connection test, and a Wipe-Mailbox function.

## Requirements

- **Python 3** with **Tkinter** (both ship with the official python.org installer and
  with most Linux distributions).
- No third-party packages, no build step.

## Usage

```bash
# Normal user mode (destructive admin features hidden)
python3 desktopimapsync.py

# Admin mode (status overview, settings, connection test, Wipe Mailbox)
python3 desktopimapsync.py --admin

# Use a different config file (default: ~/.imapsync.conf)
python3 desktopimapsync.py --config /path/to/file.conf

# Write an annotated sample config (refuses to overwrite an existing file)
python3 desktopimapsync.py --generate-config [PATH]
```

In normal mode the user enters their credentials and starts the migration; any missing
credentials are prompted for at run time.

## Admin mode

`--admin` unlocks:

- the **Status** overview — a side-by-side folder comparison with message counts for
  source and target;
- **File → Settings** — connection details and all sync options;
- **Connections → Test connection**; and
- a **Wipe Mailbox** button per side that irreversibly deletes all messages and folders
  of that mailbox (including unsubscribed folders).

## Configuration

On start, `~/.imapsync.conf` is loaded if present. Passwords are masked in the GUI.

```ini
[source]
username = user@example.com
password =
host = mail.old.example.com
port = 993
use_ssl = true
allow_insecure_ssl = false

[target]
username = user@example.com
password =
host = mail.new.example.com
port = 993
use_ssl = true
allow_insecure_ssl = false

[sync]
exclude_folders = Trash, Junk, Junk E-mail
create_missing_folders = true
skip_duplicates = true
readonly_source = true
fetch_sleep_sec = 0.0
delete_after_sync = false
delete_target_before_sync = false
bidirectional_sync = false
since_date =
before_date =
max_message_size_mb = 0
flag_filter = all
move_after_sync_folder =
strip_recent_flag = true
sync_existing_flags = false
debug = false

[log]
path = ~/imapsync
level = info
```

> The sections `[old]` / `[new]` are still accepted as a backward-compatibility
> fallback for the account sections.

Run `--generate-config` to write a fully annotated sample to start from.

## Passwords & security

- Credentials are entered by the user and used **only** to log in to the two servers;
  they are never sent anywhere else.
- **Password persistence is restricted:** in normal user mode the password is **never**
  written to the config file. Only in **admin mode** does saving the settings store the
  password — and then in **plain text**.
- The config file is created with owner-only permissions (`0o600` on Unix; an equivalent
  per-user ACL via `icacls` on Windows). Treat any saved password as sensitive.

## Platform notes

- Developed and primarily used on **Linux**; also runs on **macOS** and **Windows**
  (pure standard library + Tkinter).
- The "open IMAP connection" check uses `ss` / `lsof` on Linux/Unix and
  `netstat` / `tasklist` on Windows.

## Roadmap

- Selecting / filtering individual folders.
- Dry-run (simulate without writing to the target).
- Optional folder mapping (source → target folder name).

## Reporting issues

<https://github.com/NEOC-CH/imapdesktopsync/issues/new>

## Author

Robert Tulke
