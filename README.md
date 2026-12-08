# Notion Backup - Modular Version

A powerful, modular Python tool to automatically back up your Notion workspace with pluggable storage backends and notification systems.

## ✨ Features

- 🚀 **Export entire Notion workspace** - Complete backup of all your data
- 📦 **Pluggable storage backends** - Local, rclone (cloud storage), with more coming
- 📧 **Rich notifications** - Apprise integration for 70+ notification services
- 🔧 **Highly configurable** - Customize every aspect via environment variables
- 📝 **Detailed logging** - Comprehensive logging for debugging and monitoring
- 🔒 **Secure** - Token-based authentication with Notion
- ⚡ **Async/await support** - Fast, concurrent operations
- 🧹 **Automatic cleanup** - Keep only the most recent backups
- 📊 **Multiple export formats** - Markdown or HTML output
- 🔄 **Retry logic** - Robust error handling with exponential backoff
- 📬 **Smart notification management** - Automatically mark export notifications as read
- 🔄 **Export Recovery** - Optional Redis integration to recover from rare Notion notification failures

## 🏗️ Architecture

The tool is built with a modular, pluggable architecture:

```
src/notion_backup/
├── core/           # Core backup logic
│   ├── client.py   # Notion API client
│   └── backup.py   # Main backup orchestrator
├── storage/        # Storage backends
│   ├── local.py    # Local file storage
│   └── rclone.py   # Rclone cloud storage
├── notifiers/      # Notification backends
│   └── apprise.py  # Apprise notifications
├── config/         # Configuration management
└── utils/          # Utility functions
    └── redis_client.py # Optional Redis client for export recovery
```

## 🚀 Quick Start

### 1. Installation

```bash
# Clone the repository
git clone https://github.com/nikhilbadyal/notion.git
cd notion-backup

# Install dependencies
pip install -r requirements.txt
```

### 2. Configuration

Copy the example environment file:

```bash
cp .env.example .env
```

### 3. Get Notion Credentials

You need three values: the space ID, the `token_v2` cookie and the `file_token` cookie. The console snippet finds the space ID. Notion marks both cookies **HttpOnly**, so the snippet can't read them, and you copy them from DevTools yourself.

1. Log in to [Notion](https://www.notion.so/login) (or [app.notion.com](https://app.notion.com)) in Chrome or another Chromium-based browser.
2. **Space ID:** open the developer console (`F12` → **Console**), paste the snippet from [docs/get-credentials-console-snippet.md](docs/get-credentials-console-snippet.md) and press Enter. It prints a table of your workspaces and an `.env` block with `NOTION_SPACE_ID` filled in, and copies that block to your clipboard.
   - If you belong to more than one workspace, the snippet uses the first one. Check the table and change `NOTION_SPACE_ID` if you need a different workspace.
3. **Cookies:** in DevTools, open the **Application** tab → **Storage** → **Cookies** → the Notion domain (`https://www.notion.so` or `https://www.notion.com`; the cookies may sit under either one).
   - Type `token` in the filter box.
   - Click `token_v2` and copy the whole value from the **Cookie Value** pane. Paste it in place of `PASTE_TOKEN_V2_HERE`. Keep it exactly as shown, including any `%3A`.
   - Do the same for `file_token` and paste it in place of `PASTE_FILE_TOKEN_HERE`.
   - Alternative: in the **Network** tab, click any request to Notion and copy the values from the `Cookie:` request header.
4. Put the finished block in your `.env` file:
   - `spaceId` → `NOTION_SPACE_ID`
   - `token_v2` cookie → `NOTION_TOKEN_V2`
   - `file_token` cookie → `NOTION_FILE_TOKEN`

> **`file_token` missing?** Notion sets it only after you load an uploaded file. Open a page with an image or attachment, let it load, then refresh the cookie list.

> **Keep `token_v2` secret.** It gives full access to your Notion account, like a password. Keep `.env` out of git. Logging out of Notion cancels the token. If `python main.py test` starts failing with 401, copy a fresh `token_v2`.

### 4. Basic Configuration

Edit your `.env` file with your credentials:

```bash
# Required
NOTION_SPACE_ID=your_actual_space_id_here
NOTION_TOKEN_V2=your_actual_token_v2_here
NOTION_FILE_TOKEN=your_file_token

# Optional - defaults shown
STORAGE_BACKEND=local
EXPORT_TYPE=markdown
LOCAL_PATH=./downloads
```

### 5. Run Backup

```bash
# Simple backup
python main.py backup

# With debug logging
python main.py --debug backup

# List available backups
python main.py list

# Cleanup old backups (keep 5 most recent)
python main.py cleanup --keep 5
```

### 6. Verify Credentials

Before running a non-dry-run backup, the tool verifies `token_v2` and the space ID via a lightweight API call — no export is triggered. Dry-run mode skips the Notion API check. This check runs automatically as part of the backup pre-flight, so confirmed invalid credentials fail fast before any export or recovery work begins. An HTTP 429 rate limit is treated as inconclusive and allows the run to continue with a warning.

You can also run the check on its own:

```bash
# Verify Notion credentials without triggering an export
python main.py test
```

If `token_v2` or the space ID is invalid, the command exits with a non-zero status and a clear error message.

The `file_token` cookie (used for downloads) is checked only with a best-effort probe: an HTTP 403 produces a warning but does not fail the credential check. If downloads fail with HTTP 403, refresh `NOTION_FILE_TOKEN` from your browser and rerun; the backup session is preserved, but interactive runs prompt before resuming while non-interactive runs start fresh. To resume directly, run `python main.py backup --resume`. Notion cookies are sent only to HTTPS Notion hosts. External signed storage URLs are downloaded without them. If a cookie-authenticated download returns 403, the tool retries once without cookies in case the signed URL is self-sufficient. If the 403 persists after refreshing the token, the old export link may be bound to a previous account/session — start a fresh export with `python main.py backup --skip-resume`.

## 🐳 Docker

This project is fully containerized, allowing you to run the backup tool in a consistent and isolated environment.

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

### Running with Docker Compose

1. **Configure Environment:**
    Create a `.env` file by copying the `.env.example` and filling in your Notion credentials and other settings.

2. **Build and Run:**
    Use `docker-compose` to build the image and run the backup service.

    ```bash
    # Build the Docker image
    docker-compose build

    # Run a one-off backup
    docker-compose run --rm notion-backup
    ```

### Scheduling Backups

To run backups on a schedule, you can use a standard cron job on your host machine to execute the `docker-compose run` command.

**Example Cron Job (daily at 2 AM):**

```bash
0 2 * * * cd /path/to/notion-backup && /usr/local/bin/docker-compose run --rm notion-backup
```

## 📦 Storage Backends

### Local Storage

Store backups on local filesystem:

```bash
STORAGE_BACKEND=local
LOCAL_PATH=./downloads
MAX_BACKUPS=10
```

### Rclone Storage

Store backups on any cloud provider supported by rclone:

```bash
STORAGE_BACKEND=rclone
RCLONE_REMOTE=mycloud
RCLONE_PATH=notion-backups
RCLONE_CONFIG_PATH=/path/to/rclone.conf
KEEP_LOCAL_BACKUP=true
```

## 📧 Notifications

Get notified about backup status via 70+ services using [Apprise](https://github.com/caronc/apprise):

```bash
ENABLE_NOTIFICATIONS=true
NOTIFICATION_LEVEL=all
APPRISE_URLS=discord://webhook_id/webhook_token,mailto://user:pass@smtp.gmail.com?to=you@gmail.com
```

**Popular notification services:**

- **Discord:** `discord://webhook_id/webhook_token`
- **Slack:** `slack://TokenA/TokenB/TokenC/Channel`
- **Email:** `mailto://user:pass@domain.com?to=recipient@domain.com`
- **Telegram:** `tgram://bottoken/ChatID`
- **Microsoft Teams:** `msteams://TokenA/TokenB/TokenC/`
- **PushBullet:** `pbul://accesstoken`

[See full list of supported services](https://github.com/caronc/apprise/wiki)

## ⚙️ Configuration Reference

### Required Settings

| Variable            | Description                 |
|---------------------|-----------------------------|
| `NOTION_SPACE_ID`   | Your Notion workspace ID    |
| `NOTION_TOKEN_V2`   | Notion authentication token |
| `NOTION_FILE_TOKEN` | Notion file download token  |

### Export Settings

| Variable                  | Default    | Options            | Description          |
|---------------------------|------------|--------------------|----------------------|
| `EXPORT_TYPE`             | `markdown` | `markdown`, `html` | Export format        |
| `FLATTEN_EXPORT_FILETREE` | `false`    | `true`, `false`    | Flatten nested pages |
| `EXPORT_COMMENTS`         | `true`     | `true`, `false`    | Include comments     |
| `TIME_ZONE`               | `UTC`      | Any valid TZ name  | Timezone for export  |

### Storage Settings

| Variable          | Default       | Description               |
|-------------------|---------------|---------------------------|
| `STORAGE_BACKEND` | `local`       | `local`, `rclone`         |
| `LOCAL_PATH`      | `./downloads` | Local storage directory   |
| `MAX_BACKUPS`     | `None`        | Max local backups to keep |

### Rclone Settings

| Variable             | Default          | Description                  |
|----------------------|------------------|------------------------------|
| `RCLONE_REMOTE`      | `None`           | Rclone remote name           |
| `RCLONE_PATH`        | `notion-backups` | Path on remote               |
| `RCLONE_CONFIG_PATH` | `None`           | Rclone config file path      |
| `KEEP_LOCAL_BACKUP`  | `true`           | Keep local copy after upload |

### Notification Settings

| Variable               | Default         | Description                       |
|------------------------|-----------------|-----------------------------------|
| `ENABLE_NOTIFICATIONS` | `false`         | Enable notifications              |
| `NOTIFICATION_LEVEL`   | `all`           | `success`, `error`, `all`, `none` |
| `APPRISE_URLS`         | `""`            | Comma-separated notification URLs |
| `NOTIFICATION_TITLE`   | `Notion Backup` | Notification title prefix         |

### Advanced Settings

| Variable                     | Default | Description                                      |
|------------------------------|---------|--------------------------------------------------|
| `MAX_RETRIES`                | `3`     | Max retry attempts                               |
| `RETRY_DELAY`                | `5`     | Delay between retries (seconds)                  |
| `DOWNLOAD_TIMEOUT`           | `300`   | Download timeout (seconds)                       |
| `MAX_EXPORT_WAIT_TIME`       | `3600`  | Max time to wait for the export to be ready (seconds). Bounds both task completion and download-URL availability — raise this for large workspaces that take longer to finalize |
| `EXPORT_POLL_INTERVAL`       | `15`    | Interval between export readiness checks (seconds) |
| `MAX_RETRY_DELAY`            | `300`   | Maximum delay between retries (seconds)          |
| `MARK_NOTIFICATIONS_AS_READ` | `true`  | Mark export notifications as read after download |
| `ARCHIVE_NOTIFICATION`       | `false` | Archive export notification after upload         |

### Export Recovery Settings (Optional)

This feature uses Redis to recover from rare cases where a Notion export succeeds but the completion notification isn't received. When enabled, failed notifications are queued in Redis and processed on subsequent backup runs.

| Variable              | Default    | Description                                                   |
|-----------------------|------------|---------------------------------------------------------------|
| `REDIS_HOST`          | None       | Redis server hostname (enables feature)                       |
| `REDIS_PORT`          | 6379       | Redis port                                                    |
| `REDIS_DB`            | 0          | Redis database number (0-15)                                  |
| `REDIS_USERNAME`      | None       | Redis username (for ACL, Redis 6+)                            |
| `REDIS_PASSWORD`      | None       | Redis password (optional)                                     |
| `REDIS_SSL`           | false      | Enable SSL/TLS for Redis connection                           |
| `REDIS_SSL_CA_CERTS`  | None       | Path to Redis CA certificate file                             |
| `REDIS_SSL_CERT_REQS` | "required" | SSL certificate requirements ('required', 'optional', 'none') |

**Note:** Redis is completely optional. If `REDIS_HOST` is not set, the feature is disabled and backups proceed normally. Install Redis via your package manager or Docker for production use. For TLS-enabled Redis servers (common in cloud providers), set `REDIS_SSL=true` and provide certificate details if required.

## 🔧 Command Line Usage

```bash
# Run backup (default command)
python main.py
python main.py backup

# List available backups
python main.py list

# Clean up old backups
python main.py cleanup --keep 5

# Test configuration
python main.py test

# Enable debug logging
python main.py --debug backup
```

## 🔌 Extending the System

### Adding New Storage Backends

1. Create a new class inheriting from `AbstractStorage`
2. Implement required methods: `store`, `list_backups`, `cleanup_old_backups`, `test_connection`
3. Register in `BackupManager._create_storage_backend()`

### Adding New Notifiers

1. Create a new class inheriting from `AbstractNotifier`
2. Implement required methods: `send_notification`, `test_connection`
3. Register in `BackupManager._create_notifier()`

## 📋 Example Configurations

### Personal Local Backup

```bash
# .env
NOTION_SPACE_ID=your_space_id
NOTION_TOKEN_V2=your_token
NOTION_FILE_TOKEN=your_file_token

STORAGE_BACKEND=local
LOCAL_PATH=./backups
MAX_BACKUPS=7

ENABLE_NOTIFICATIONS=true
APPRISE_URLS=mailto://user:pass@gmail.com?to=you@gmail.com
MARK_NOTIFICATIONS_AS_READ=true
```

### Cloud Backup with Discord Notifications

```bash
# .env
NOTION_SPACE_ID=your_space_id
NOTION_TOKEN_V2=your_token
NOTION_FILE_TOKEN=your_file_token

STORAGE_BACKEND=rclone
RCLONE_REMOTE=gdrive
RCLONE_PATH=backups/notion
KEEP_LOCAL_BACKUP=false

ENABLE_NOTIFICATIONS=true
APPRISE_URLS=discord://webhook_id/webhook_token
NOTIFICATION_LEVEL=all
```

### Enterprise Setup

```bash
# .env
NOTION_SPACE_ID=your_space_id
NOTION_TOKEN_V2=your_token
NOTION_FILE_TOKEN=your_file_token

STORAGE_BACKEND=rclone
RCLONE_REMOTE=s3backup
RCLONE_PATH=company-notion-backups
RCLONE_ADDITIONAL_ARGS=--transfers=8,--checkers=16

ENABLE_NOTIFICATIONS=true
APPRISE_URLS=slack://TokenA/TokenB/TokenC/general,mailto://backup@company.com?to=it@company.com
NOTIFICATION_LEVEL=all

MAX_RETRIES=5
RETRY_DELAY=10
```

## 🤖 Automation

### Cron Job (Linux/macOS)

```bash
# Daily backup at 2 AM
0 2 * * * cd /path/to/notion-backup && python main.py backup

# Weekly cleanup (keep 30 backups)
0 3 * * 0 cd /path/to/notion-backup && python main.py cleanup --keep 30
```

### Windows Task Scheduler

Create a task that runs:

```
Program: python
Arguments: /path/to/notion-backup/main.py backup
Start in: /path/to/notion-backup
```

## 🐛 Troubleshooting

### Common Issues

#### "Configuration Error: Field required"

- Ensure all required environment variables are set
- Check `.env` file syntax

#### "Storage connection failed"

- For local: Check directory permissions
- For rclone: Test rclone config with `rclone lsd remote:`

#### "Export task failed"

- Token may have expired - get new tokens from browser
- Check network connectivity
- Verify space ID is correct

#### "Failed to extract download URL" / "url_not_ready" on large workspaces

For large workspaces, Notion can report the export task as complete in
`getTasks` while the `export-completed` notification (which carries the
download link) is still being prepared. The tool now keeps polling for the
download URL for up to `MAX_EXPORT_WAIT_TIME` seconds (default 1 hour) within
the same run, so it should complete on its own. If you still see
`url_not_ready`, the export is taking longer than that window — raise
`MAX_EXPORT_WAIT_TIME` (and optionally lower `EXPORT_POLL_INTERVAL` for more
frequent checks). The backup session is preserved, so a subsequent run will
resume the same export rather than starting over.

#### "Notification failed"

- Test notification URLs independently
- Check URL format in Apprise documentation

### Debug Mode

Enable debug logging for detailed troubleshooting:

```bash
python main.py --debug backup
```

Debug output includes:

- Environment info (Python version, platform, `requests` version)
- Export task IDs, task states, page counts, and retry progress
- HTTP status codes and download hosts/paths with query signatures redacted
- Rate-limit events when Notion throttles a request

Debug output never includes token characters, response bodies, or signed URL query parameters.

### Testing Configuration

```bash
# Test all connections
python main.py test

# Test specific components
python -c "from src.notion_backup.config import Settings; s=Settings(); print('Config loaded successfully')"
```

## 🔒 Security Notes

- Store `.env` file securely, never commit to version control
- `NOTION_TOKEN_V2` provides full workspace access
- Tokens expire after ~1 year or on logout
- Use environment variables in production instead of `.env` files
- Regularly rotate tokens and review access

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Add tests for new functionality
4. Ensure all tests pass
5. Submit a pull request
