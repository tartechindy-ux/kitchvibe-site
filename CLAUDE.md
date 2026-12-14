# KitchVibe Store - Project Context

## Overview
KitchVibe is a kitchen product affiliate marketing site at `thekitchvibe.store`. Products are managed in the yt boi app and exported to a GitHub Pages site.

## Key Locations
- **yt boi app**: `/Volumes/My Passport/ytboi/app`
- **GitHub repo**: `https://github.com/tartechindy-ux/kitchvibe-site`
- **Local clone**: `/Users/marchedlund/Projects/kitchvibe-site`
- **Domain**: `thekitchvibe.store` (GitHub Pages)

## Identifiers
- **Kitchvibe profile ID**: `stocks-and-bitcoin-44b5`
- **Amazon affiliate tag**: `tartech01-20`
- **Instagram**: `@the_kitch_vibe`

## Automated Workflow (n8n)

### Full Pipeline
```
n8n workflow runs every 2 hours
    │
    ▼ Find products with 2+ approved video candidates
    │
    ▼ POST /api/compile - create compilation video
    │   • 15s clips from each source
    │   • 3s crossfade transitions
    │   • Website branding overlay
    │
    ▼ POST /api/website/export - update products.json + images
    │
    ▼ git push to GitHub (site updates)
    │
    ▼ Schedule to Instagram at random time
    │
    ▼ Max 15 videos/day
```

### n8n Workflow Files
- `/Volumes/My Passport/ytboi/app/n8n/compile-and-publish.json` - **Main compilation workflow**
- `1-product-research.json` - Find Amazon products (daily)
- `2-video-search-queue.json` - Search YouTube for videos (every 6h)
- `3-affiliate-publishing-events.json` - Webhook events

## API Endpoints

### Website Export
- `GET /api/website/export?profile=stocks-and-bitcoin-44b5` - Preview export
- `POST /api/website/export` - Export products + images
  ```json
  {"profileId":"stocks-and-bitcoin-44b5","targetDir":"/Users/marchedlund/Projects/kitchvibe-site"}
  ```

### Video Compilation (NEW)
- `POST /api/compile` - Create compilation from multiple videos
  ```json
  {
    "profileId": "stocks-and-bitcoin-44b5",
    "asin": "B07XXXXXX",
    "clips": [
      {"jobId": "uuid-1", "duration": 15},
      {"jobId": "uuid-2", "duration": 15}
    ],
    "branding": {
      "website": "thekitchvibe.store",
      "logo": "/path/to/logo.png"
    }
  }
  ```

- `POST /api/jobs/import-file` - Import local video file
  ```json
  {
    "profileId": "stocks-and-bitcoin-44b5",
    "file": "/path/to/video.mp4",
    "title": "Product Review",
    "asin": "B07XXXXXX",
    "autoSchedule": true
  }
  ```

## Key Files
- `/Volumes/My Passport/ytboi/app/lib/compile.js` - FFmpeg compilation with crossfade + branding
- `/Volumes/My Passport/ytboi/app/server.js` - API endpoints (lines 874-999 for compile/import)

## Commands
```bash
# Start server
cd "/Volumes/My Passport/ytboi/app" && node server.js

# Manual deploy
cd ~/Projects/kitchvibe-site
curl -X POST http://localhost:4380/api/website/export \
  -H "Content-Type: application/json" \
  -d '{"profileId":"stocks-and-bitcoin-44b5","targetDir":"/Users/marchedlund/Projects/kitchvibe-site"}'
git add . && git commit -m "Update products" && git push

# Test compilation
curl -X POST http://localhost:4380/api/compile \
  -H "Content-Type: application/json" \
  -d '{"profileId":"stocks-and-bitcoin-44b5","clips":[{"jobId":"JOB_ID","duration":15}]}'
```

## n8n Setup
1. Import `/Volumes/My Passport/ytboi/app/n8n/compile-and-publish.json`
2. Create credential: Header Auth named "yt boi token"
   - Header: `Authorization`
   - Value: `Bearer <token from yt boi settings>`
3. Activate workflow
