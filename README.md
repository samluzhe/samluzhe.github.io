# Zhe (Sam) Lu — personal academic website

**Live site: [samluzhe.github.io](https://samluzhe.github.io/)**

The personal academic website of Zhe (Sam) Lu (鲁哲), a biomedical engineer
(B.Eng. Biomedical Engineering, Imperial College London; M.Sc. Biomedical
Engineering, Nanyang Technological University, Singapore, commencing August
2027) working on computational imaging, medical AI and point-of-care
instruments.

鲁哲的个人学术主页：计算成像、医疗人工智能与即时诊断器械；帝国理工学院生物医学工程学士，
南洋理工大学生物医学工程硕士（2027 年 8 月入学）。

The site is a single self-contained page, in English and 中文.

## What's on the site

- **Research directions** — four areas, each with the methods and the projects
  behind it: computational imaging and image-guided therapy; neural interfaces,
  biosignals and auditory prosthetics; clinical AI, embedded instruments and
  diagnostic translation; computational biomechanics and smart implants.
- **Selected projects** — five exhibits with the data, models and devices
  behind them:
  - Sparse-slice 3D cardiac ultrasound: from 2D slices to a patient-specific
    heart (Imperial College London)
  - DNN-assisted hearing aid: speech denoising and acoustic feedback
    suppression on-device (REAK Medical)
  - Decoding hand gestures from sEMG: a custom CNN tuned across 5,000+ trials
    (University of Pennsylvania research programme, 2021)
  - Clinical AI inside the instrument: firmware, edge inference and hospital
    trials (REAK Medical)
  - Dental implant system: biomaterials-informed design reviews
- **From research to a verified device** — the path from modelling to
  regulatory evidence in a medical-device company.
- **Research and industry experience, training, skills, contact** — with the
  CV as PDF in English and 中文.

## Interactive figures

All drawn live in the page, in plain JavaScript with no libraries:

- Fig. 2 — draggable raw B-mode / U-Net mask comparison
- Fig. 3 — screen recording of the segmentation review tool
- Fig. 4 — 3D left-ventricle model: slice planes cut the mesh at arbitrary
  angles, with Sparse views / GHD–DVS fit / Dense mesh modes
- Fig. 6 — behind-the-ear hearing-aid model: exploded and assembled views
- Fig. 7 — looped animation comparing microphone input (speech in noise, a
  growing 4 kHz howl) with the edge-DNN output
- Fig. 8 — two-panel spectrum schematic: linear-gain baseline vs on-device
  edge-DNN
- Fig. 9 — four-channel sEMG console
- Fig. 13 — numbered hotspots on the dental implant system

Between the chapters, a single-lead ECG trace draws itself in on scroll
(shown statically under reduced motion).

## Languages and links

- The `中文` button switches the whole page between English and 中文;
  `?lang=zh` opens directly in Chinese.
- Opening a research direction brings the matching projects forward. The same
  view can be linked directly: `?focus=imaging`, `?focus=bio`, `?focus=edge`,
  `?focus=implants` (combine with `&lang=zh`).
- `Ctrl/Cmd + P` prints a clean copy: direction panels open, banners and
  interactive controls hidden.
- `prefers-reduced-motion` is respected: canvases render one static frame and
  the video stays on its poster.

## How it is built

- Everything lives in `index.html`: HTML, CSS and JavaScript inline. The page
  opens offline straight from disk, and makes no network requests beyond its
  own files — no frameworks, no analytics, no cookies.
- `img/` — figures, videos and the animation.
- `files/` — the CV as PDF (English and 中文).
- `.nojekyll` — tells GitHub Pages to serve the files as they are.

```
index.html      the whole site
img/            figures, 3D assets, videos
files/          CV PDFs
.nojekyll
README.md
```

## Updating the site

Edit `index.html`, commit, and push to `main`. GitHub Pages redeploys
automatically.

## Contact

zhesamlu@outlook.com

## Note

© 2026 Zhe (Sam) Lu. The text, figures and CVs on this site are personal
material; please ask before reusing them.
