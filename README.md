# X Video Sentinel

**Client-Side Video Originality Checker for X Creators**

A privacy-first tool with real perceptual hashing (dHash) and a personal IndexedDB corpus. Built in direct response to the June 2026 creator discussion about recycled content enforcement on 𝙏.

> **Status:** v1.3 — Real perceptual hashing + Personal Corpus enabled. Ready for public deployment and daily creator use.

---

## What It Does

- Upload any video locally (nothing leaves your browser)
- Instant metadata + thumbnail extraction
- Run analysis with real perceptual hash comparison
- Check against your personal corpus and demo corpus
- Get a Freshness Score + actionable recommendations
- Export timestamped JSON report
- Build and manage your private video reference library

**Important:** This is v1.3 with real client-side dHash computation. Results use local perceptual fingerprints for meaningful similarity detection.

---

## Why It Exists

In early June 2026, X strengthened video originality signals. Many good-faith creators raised a legitimate concern: there was no practical way to know if content they were bringing from other platforms had already been posted on 𝙏 years earlier.

This tool is a direct, evidence-based response to that gap.

---

## Quick Start

1. Open `index.html` or `x-video-sentinel-v1.3.html` in any modern browser
2. Drag & drop or click to upload a video
3. Click **ANALYZE & CHECK PERSONAL CORPUS**
4. Review results, save to your corpus if desired
5. Use the corpus management to view, export, or import your library

Works completely offline after the first load.

---

## Features (v1.3)

- Real client-side dHash perceptual hashing (64-bit difference hash)
- Personal IndexedDB corpus for private reference library
- Automatic comparison against personal + demo corpus
- Hamming distance based similarity scoring
- Full corpus management (view, delete, export, import)
- Downloadable JSON reports
- Clean, professional dark UI
- Keyboard accessible + responsive
- 100% local processing

---

## Deployment

### GitHub Pages (Recommended for this repo)

1. Go to repo **Settings → Pages**
2. Source: Deploy from a branch → `main` (root)
3. Save. Your site will be live at `https://AdventureNLearn.github.io/x-video-sentinel`

### Alternative: Vercel / Netlify

1. Import this repo
2. Deploy as static site

---

## Project Structure

```
x-video-sentinel/
├── index.html                 # Landing page
├── x-video-sentinel-v1.3.html # Full tool with perceptual hashing + corpus
├── README.md                  # This file
```

---

## Version History

**v1.3** (June 2026)
- Added full Personal Corpus with IndexedDB
- Real dHash computation and Hamming distance matching
- Separate personal and demo corpus results
- Corpus management modal with export/import

**v1.2** (June 2026)
- Implemented real client-side perceptual hashing (dHash)

**v1.1** (June 2026)
- Hardened prototype with help modal and accessibility

---

## Credits

Built as a public tool in response to creator feedback on X.
Not affiliated with X Corp.

---

**Built with AOS principles • Evidence-first • Local-first**