# Himanshu Kumar 94 — 3D Lighting & Architectural Visualization Portfolio

Static portfolio website showcasing **MasterPlan 141** — including the 41-shot architectural walkthrough reel, an interactive Blender Workbench-to-Final render comparison, a curated 16:9 widescreen gallery, and native 4:5 / 9:16 portrait composition studies.

## Project Structure

```text
├── index.html
├── .gitignore
├── README.md
└── assets/
    ├── images/
    │   ├── widescreen/   # 23 curated 16:9 WebP renders (1920x1080 + 960x540 thumbnails)
    │   ├── portrait/     # 4 native 4:5 (1080x1350) & 9:16 (1080x1920) WebP studies + thumbnails
    │   └── progression/  # 5 Blender Workbench geometry passes for side-by-side comparison
    └── video/
        └── masterplan-141-walkthrough-1080p.mp4  # 3:30 1080p H.264 faststart walkthrough (36.2 MB)
```

> **Note:** Raw uncompressed source files in `Media/` are excluded via `.gitignore` so the repository stays lightweight and compatible with GitHub and static hosting limits.

## Publishing / Hosting

- **GitHub Pages / Netlify / Vercel:** Ready to deploy directly from the root directory (`index.html` + `assets/`). Every file is under GitHub's 50 MB warning threshold.
- **Note on Cloudflare Pages:** Cloudflare Pages enforces a 25 MiB per-file limit, so if deploying there instead of GitHub Pages or Netlify, either re-encode the walkthrough video under 24 MB (`720p`) or host the video externally.
