# DragonsHosting Bot Backup

Safe public backup of the DragonsHosting Discord bot source.

## Setup

1. Copy `.env.example` to `.env`.
2. Fill in your own Discord bot token, client ID, guild ID and transcript secret.
3. Never commit `.env`.
4. Install dependencies for your runtime environment.
5. Start the bot with your normal process manager.

## Security

This backup intentionally excludes live secrets, webhook URLs, SSH keys, API keys, transcripts, logs, `node_modules`, build output and archives.
