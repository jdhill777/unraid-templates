# Caesura Unraid Template

Unraid Community Apps template for [Caesura](https://github.com/RogueOneEcho/caesura) - a FLAC transcoding tool for RED/OPS music trackers.

## Installation

### Option 1: Community Apps (once approved)
Search for "Caesura" in Community Apps and click Install.

### Option 2: Manual Template Install
1. Copy `caesura.xml` to `/boot/config/plugins/dockerMan/templates-user/`
2. Go to Docker tab → Add Container → Select "caesura" from Template dropdown

## Post-Install Setup

### Step 1: Create config.yml

After installing the container, create your config file:

```bash
nano /mnt/user/appdata/caesura/config.yml
```

Add your tracker credentials:

```yaml
# Required - get these from your tracker
announce_url: https://flacsfor.me/YOUR_ANNOUNCE_KEY/announce
api_key: "YOUR_API_KEY"

# Optional - auto-detected from announce_url if not set
# indexer: red
# indexer_url: https://redacted.sh
```

**Where to find these:**
- **announce_url**: Your tracker's upload page has your personal announce URL
- **api_key**: Settings → Access Settings → Create an API Key (needs "Torrents" permission)

### Step 2: Verify Installation

Open the container console (click the Caesura icon → Console) and run:

```bash
caesura --help
```

You should see the available commands.

### Step 3: Test with a Source

```bash
caesura verify [torrent-id-or-url]
```

## Usage

All commands are run from the container console:

```bash
# Verify a source is suitable for transcoding
caesura verify 142659

# Generate spectrograms
caesura spectrogram 142659

# Transcode to MP3
caesura transcode 142659

# Upload to tracker
caesura upload 142659

# Batch process all torrents in a directory
caesura batch /content/path/to/torrents
```

## Path Mappings

| Container Path | Default Host Path | Purpose |
|---------------|-------------------|---------|
| `/config` | `/mnt/user/appdata/caesura` | config.yml lives here |
| `/content` | `/mnt/user/data/media/music` | Your music library (read-only) |
| `/output` | `/mnt/user/appdata/caesura/output` | Transcoded files + .torrent files |
| `/cache` | `/mnt/user/appdata/caesura/cache` | Queue tracking + temp files |

## Important Notes

- This is a **CLI tool**, not a web service. There's no WebUI.
- The container stays running so you can exec commands into it.
- Your content path is mounted read-only for safety.
- Check spectrograms before uploading to avoid warnings/bans.

## Support

- [Caesura GitHub Discussions](https://github.com/RogueOneEcho/caesura/discussions)
- [Full Config Documentation](https://github.com/RogueOneEcho/caesura/blob/main/CONFIG.md)
