# Label Studio Backup

This repository contains a complete backup of Label Studio installation and data from server 152.136.180.87.

## Contents

- **data/**: Complete Label Studio data directory from `/root/.local/share/label-studio/`
  - `label_studio.sqlite3`: Main SQLite database containing all projects, tasks, and annotations
  - `export/`: Exported project files
  - `media/`: Uploaded media files organized by project
  - `.env`: Environment configuration

## Restore Instructions

To restore this backup on a new server:

1. Install Label Studio
2. Stop the Label Studio service
3. Copy the contents of `data/` to `/root/.local/share/label-studio/` (or your Label Studio data directory)
4. Ensure correct permissions
5. Restart Label Studio

The database and all uploaded files will be restored with your previous data intact.

## Backup Date

Backed up on: 2025-11-27
