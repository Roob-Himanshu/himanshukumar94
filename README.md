# Himanshu Kumar 94 — 3D Lighting & Architectural Visualization Portfolio

Static portfolio website showcasing **MasterPlan 141** — including the 41-shot architectural walkthrough reel, an interactive Blender Workbench-to-Final render comparison, a curated 16:9 widescreen gallery, and native 4:5 / 9:16 portrait composition studies.

## Project Structure

```text
├── index.html
├── .gitignore
├── .nojekyll
├── README.md
└── assets/
    ├── images/
    │   ├── widescreen/   # 23 curated 16:9 WebP renders (1920x1080 + 960x540 thumbnails)
    │   ├── portrait/     # 4 native 4:5 (1080x1350) & 9:16 (1080x1920) WebP studies + thumbnails
    │   └── progression/  # 5 Blender Workbench geometry passes for side-by-side comparison
    └── video/
        └── masterplan-141-walkthrough-1080p.mp4  # 3:30 1080p H.264 faststart walkthrough (36.2 MB)
```

> **Note:** Raw uncompressed source files in `Media/` are excluded via `.gitignore` so the repository stays lightweight and well within GitHub and GitHub Pages limits.

## Publishing on GitHub Pages

This site is ready to deploy directly through **GitHub Pages** from the root directory (`index.html`, `.nojekyll`, and `assets/`). Every file in the repository is under GitHub's 50 MB warning threshold.

1. Open **Settings → Pages** in the `Roob-Himanshu/himanshukumar94` repository on GitHub.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. GitHub Pages will publish the live site at `https://roob-himanshu.github.io/himanshukumar94/`.
