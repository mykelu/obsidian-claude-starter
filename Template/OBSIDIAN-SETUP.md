# Obsidian Setup Guide

This guide will help you configure Obsidian to work optimally with this template.

## Initial Setup

### 1. Open Vault in Obsidian

1. Download and install [Obsidian](https://obsidian.md)
2. Open Obsidian
3. Click **Open folder as vault**
4. Select the `Template` folder

### 2. Configure Daily Notes

**Settings → Core Plugins → Daily Notes**

- **Enable**: Turn on Daily Notes plugin
- **New file location**: `1.Daily Notes`
- **Template file location**: `1.Daily Notes/_Daily Note Template`
- **Date format**: `YYYY-MM-DD`
- **Open daily note on startup**: Optional (recommended for daily SKIF workflow)

### 3. Configure Templates (Optional)

If you want to use Obsidian's template insertion:

**Settings → Core Plugins → Templates**

- **Enable**: Turn on Templates plugin
- **Template folder location**: `1.Daily Notes` (or create a dedicated `Templates` folder)

### 4. Recommended Core Plugins

These come with Obsidian - just enable them:

- ✅ **Daily notes** - Essential for SKIF workflow
- ✅ **Templates** - For template insertion
- ✅ **Backlinks** - See connections between notes
- ✅ **Graph view** - Visualize note relationships
- ✅ **File recovery** - Automatic snapshots
- ✅ **Outgoing links** - See what each note links to
- ✅ **Tag pane** - Browse by tags
- ✅ **Page preview** - Hover to preview links

### 5. Recommended Community Plugins (Optional)

**Settings → Community Plugins → Browse**

These enhance the template experience but aren't required:

- **Calendar** - Visual calendar for daily notes
- **Templater** - Advanced template features (dynamic dates, prompts)
- **Dataview** - Query and display note data (e.g., list all incomplete Must-Dos)
- **Tasks** - Enhanced task management and queries
- **Periodic Notes** - Weekly/monthly/quarterly notes
- **Homepage** - Set Home.md as your startup page

## Appearance Customization

### Theme

**Settings → Appearance → Themes**

Choose any theme you like. Popular options:
- **Minimal** - Clean, distraction-free
- **Things** - macOS Things-inspired
- **California Coast** - Soft, easy on eyes

### Font

**Settings → Appearance → Font**

The template works with any font, but monospace options work well for code/technical notes.

## Advanced Configuration

### Hotkeys

**Settings → Hotkeys**

Recommended shortcuts for SKIF workflow:

- **Daily notes: Open today's note** - `Cmd/Ctrl + D`
- **Templates: Insert template** - `Cmd/Ctrl + T`
- **Command palette** - `Cmd/Ctrl + P`

### File Organization

**Settings → Files & Links**

- **Default location for new notes**: `Root of vault` (or create an `Inbox` folder)
- **New link format**: `Shortest path when possible`
- **Use [[WikiLinks]]**: ✅ Enabled (default)
- **Automatically update internal links**: ✅ Enabled

## Using the Daily Note Template

### Option 1: Manual Copy-Paste

1. Open `1.Daily Notes/_Daily Note Template.md`
2. Copy the entire content
3. Create a new daily note (via Daily Notes plugin)
4. Paste the template

### Option 2: Templater Plugin (Advanced)

1. Install **Templater** community plugin
2. Move `_Daily Note Template.md` to a templates folder
3. Update template with Templater syntax (e.g., `<% tp.date.now("YYYY-MM-DD") %>`)
4. Configure Templater to auto-insert on new daily notes

### Option 3: Native Templates

1. Enable **Templates** core plugin
2. Set template folder location
3. Create new note, then run "Templates: Insert template" command

## Syncing Across Devices (Optional)

### Option 1: Obsidian Sync ($10/month)

- Official, encrypted, seamless
- **Settings → Obsidian Sync**

### Option 2: iCloud/Dropbox/Google Drive

- Store vault in cloud folder
- Open same folder on all devices
- **Note**: Can cause sync conflicts with daily notes

### Option 3: Git (Advanced)

- Use Git for version control
- Commit daily changes
- Sync via GitHub/GitLab
- Plugin: **Obsidian Git** (auto-commit)

## Mobile Setup

1. Install Obsidian on iOS/Android
2. Open the same vault folder (via cloud sync or Obsidian Sync)
3. Configure Daily Notes plugin identically
4. Daily notes will work seamlessly across devices

## Troubleshooting

### Daily Notes Not Creating from Template

- Check **Settings → Daily Notes → Template file location**
- Ensure path is exactly: `1.Daily Notes/_Daily Note Template`
- No leading `/` in the path

### WikiLinks Not Working

- Ensure **Settings → Files & Links → Use [[WikiLinks]]** is enabled
- Link format should be `[[Note Name]]` not `[Note Name](path)`

### Templates Not Appearing

- Check template folder path in settings
- Ensure template files are in the correct location
- Try restarting Obsidian

## Next Steps

1. Return to [[README]] for quick start guide
2. Open [[Home]] as your daily dashboard
3. Fill out [[Mission]] to personalize the system
4. Create your first daily note and run the SKIF protocol

---

**Need more help?** Check [Obsidian Help](https://help.obsidian.md) or the [Obsidian Forum](https://forum.obsidian.md)
