# PropHand — Project Page

Project website for **PropHand: A Force-Aware Open-Source Dexterous Robot Hand** (IROS 2026).

Built with the Nerfies / Academic Project Page template (Bulma + MathJax), the same family of template used by pages like [DyWA](https://pku-epic.github.io/DyWA/).

## Local preview

```bash
cd prophand-website
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a new GitHub repo, e.g. `prophand` (or `<user>.github.io/prophand`).
2. Push the contents of this folder to the repo root:
   ```bash
   cd prophand-website
   git init
   git add .
   git commit -m "PropHand project page"
   git branch -M main
   git remote add origin https://github.com/<USERNAME>/prophand.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   pick `main` / `/ (root)`, Save.
4. Site goes live at `https://<USERNAME>.github.io/prophand/` within ~1 minute.

## Things to fill in (search index.html for these placeholders)

| Placeholder | Where | What to put |
|---|---|---|
| `ARXIV_LINK_HERE` | Paper buttons | arXiv abstract URL |
| `CODE_REPO_LINK_HERE` | Paper buttons | GitHub code repo |
| `VIDEO_LINK_HERE` | Paper buttons | Video URL (YouTube page) |
| `HARDWARE_LINK_HERE` | Paper buttons | BOM / CAD / build docs link |
| `VIDEO_ID` | Video section `<iframe>` | YouTube video ID only (e.g. `dQw4w9WgXcQ`) |
| author `<a href="#">` | Hero authors | personal homepage links (optional) |

- The paper PDF is bundled at `static/PropHand.pdf` and linked by the **Paper** button.
- To use a **local** demo video instead of YouTube, drop the file in `static/videos/` and
  replace the `<iframe>` with:
  ```html
  <video controls playsinline><source src="static/videos/demo.mp4" type="video/mp4"></video>
  ```

## Structure

```
prophand-website/
├── index.html
├── .nojekyll
├── static/
│   ├── PropHand.pdf
│   ├── css/index.css
│   ├── images/         # all figures from the paper
│   └── videos/         # (drop demo videos here)
└── README.md
```
