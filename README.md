# Checklist Builder

Build a one-page PDF checklist on demand. Pick items from a shared database, sort them into your own categories, add one-off items, and export. Presets and the item database are shared by everyone who connects to the same data folder.

## Files

```
Checklist Builder/
  checklist-builder-shared.html   the applet (open this)
  README.md                       this file
  checklist-data/                 shared data, created on first connect
    items.json                    the item database
    presets/                      one .json file per saved preset
    backups/                      automatic copies of items.json
```

## Requirements

- **Chrome or Edge.** Other browsers can't write to the shared folder. They still run the applet, with CSV import/export only.
- Read/write access to the shared folder.
- The PDF library loads from cdnjs.cloudflare.com, so PDF export needs access to that site.

## First-time setup

1. Open `checklist-builder-shared.html` in Chrome or Edge.
2. Click **Connect shared folder** and pick the `checklist-data` folder (create it from the picker if it doesn't exist) and allow access.
3. The first person to connect fills the folder with the starting database and preset. Everyone else connects to the same folder the same way, once per browser.

In later sessions the applet may ask you to click **Reconnect**. Choosing "Allow on every visit" in Chrome's permission prompt usually makes this automatic.

## Using it

- **Database (left):** search or filter, then click **+** to add an item to the highlighted category, or drag it in. **⋮** adds an item with its sub-items.
- **Checklist (right):** add, rename and reorder categories. Drag items to reorder them or move them between categories. ⇥ indents or outdents an item.
- **Custom item:** type it into a category's box. Tick *save to database* to keep it for everyone.
- **Presets:** *Save as preset* stores the title, notes and categories. *Load preset* restores them. Saving with an existing name overwrites it.
- **Export PDF:** always one page. Short lists use one column, longer lists two, and text shrinks to fit.

## Editing the database

Click **Edit database…** to change names, groups and sub-item links in a table. You can add or delete items, move selected rows to another group, and rename a group everywhere at once.

For large changes, use **Export CSV**, edit it in Excel, then **Import CSV…**. The import shows a preview (new / changed / removed) before anything is applied. Rows match existing items by `id` if that column is present, otherwise by group + name. New lists only need `name`, `group` and optionally `parent`.

Don't hand-edit `items.json` while people are using the applet. Use the editor or CSV.

## How syncing works

- Changes to the database or presets save to the folder about 1.5 seconds after you make them, and the applet re-checks when you return to its tab.
- Several people can work at once. Changes to different items are merged. If two people edit the same item at the same moment, the later save wins.
- Checklists in progress stay in your own browser and are not shared. Use a preset to share one.
- Without a connection the applet still works, but changes stay on that computer.

## Backups and recovery

Every save of `items.json` first copies the previous version to `backups/`. The newest 30 are kept, plus one per day for 90 days.

- To restore, click **Backups…**, find the version by date and item count, and click **Restore**.
- If `items.json` is unreadable or suddenly much smaller, the applet stops writing and offers **Restore from backup…**. Use **Accept file as is** only if the change was intentional.
- Manual fallback: with the applet closed, copy a file from `backups/` over `items.json`.

## Troubleshooting

| Symptom | Fix |
|---|---|
| "Needs reconnecting" | Click **Reconnect** and allow access. |
| "Sync failed" | Check the drive is reachable, then click **Sync now**. |
| New presets from others missing | Click **Sync now**. |
| Duplicate items | Remove them in **Edit database…**. |
| Items look wrong after an import | Restore the backup made just before it. |
