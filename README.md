# demo-TW-LegalBench

Project page for **TW-LegalBench: Measuring Taiwanese Legal Understanding** — ICAIL '26 (International Conference on Artificial Intelligence and Law), Singapore, June 8–12 2026.

🔗 Live: open `index.html` in any browser, or deploy via GitHub Pages.

## Contents

```
demo-TW-LegalBench/
├── index.html          single-file static project page
├── static/
│   └── paper.pdf       camera-ready paper PDF
└── README.md           this file
```

## Deploy to GitHub Pages

The page is a single self-contained HTML file with no build step.

```bash
git add index.html static/ README.md
git commit -m "Initial project page"
git push origin main
# GitHub → Settings → Pages → Source: main, /(root) → Save
```

## Related

- **Source code**: <https://github.com/feiyuehchen/TW-LegalBench>
- **Dataset**: <https://huggingface.co/datasets/feiyuehchen/TW-LegalBench-test2>
- **Paper PDF**: [`static/paper.pdf`](static/paper.pdf)

## Page design

Single-file `index.html` with embedded CSS and JS. Aesthetic is an *editorial judicial dossier* — warm aged-cream palette, deep oxblood accents, and an editorial serif type system (Fraunces + Newsreader, with Noto Serif TC for Traditional Chinese passages).

Structural conventions for academic project pages (title block → authors → links → abstract → sections) draw on the widely used templates by [Park et al. — Nerfies](https://nerfies.github.io/) and [Eliahu Horwitz — Academic Project Page Template](https://github.com/eliahuhorwitz/Academic-project-page-template). The visual language (typography, palette, layout, motion) is custom for this paper.

## Notes

The numbers shown on the page reflect the **paper-time snapshot** — 16,493 MCQs / 117 OEQs / 14,325 LJP instances — not the latest Hugging Face dataset revision (which has 16,643 MCQs after a small post-submission update). Always treat the paper PDF as authoritative.

## Citation

```bibtex
@inproceedings{chen2026twlegalbench,
  title     = {TW-LegalBench: Measuring Taiwanese Legal Understanding},
  author    = {Chen, Fei-Yueh and Lin, Chun Huang and Hsu, Chan Wei and
               Yeh, Kuan Hsuan and Chen, Zih-Ching and Chen, Kuan-Ming and
               Huang, Patrick Chung-Chia},
  booktitle = {Proceedings of the International Conference on Artificial Intelligence and Law (ICAIL '26)},
  year      = {2026},
  publisher = {ACM},
  address   = {Singapore}
}
```
