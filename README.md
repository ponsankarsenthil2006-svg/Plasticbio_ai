# PlasticBio AI

**An AI-driven tool to identify plastic waste and support plastic-degradation research.**
Team **UYIRTECH** · HackNorth: Polar Edition · Open Innovation (Track 5) · Problem Statement 2.3 · VIT Chennai, 17–18 December 2026

Upload a photo of a plastic item. PlasticBio AI classifies it as **PET, HDPE, LDPE or PP** and suggests a recycling or research next step. If the model is not confident (below 70%), it asks for a clearer photo instead of guessing.

## Status

This is a hackathon prototype.

- The website and UI are complete.
- Predictions come from a **Teachable Machine image model that you connect** (see below). Until you do, the site runs in preview mode and shows no predictions.
- Accuracy (98%), speed (3 s) and test size (50 images) are **targets**, not measured results. Replace them with your real numbers once you have tested.
- The microbial-degradation component is currently a research roadmap item, not a working feature.

## Features

- Photo upload (camera or gallery, drag and drop on desktop)
- In-browser classification, so photos are never sent to a server
- Confidence threshold with a "clearer photo" message
- Plastic-type guide with recycling suggestions
- Responsive, keyboard accessible, respects reduced motion

## Tech stack

HTML, CSS and vanilla JavaScript (no build step) · TensorFlow.js · Teachable Machine image library · Model trained with Teachable Machine / Google Colab · Hosted on Netlify

## Connect your model

1. Train an image project at <https://teachablemachine.withgoogle.com/>. Name your classes with the plastic type, e.g. `PET`, `HDPE`, `LDPE`, `PP`.
2. Click **Export Model → Tensorflow.js → Upload (shareable link)** and copy the link.
3. Open `config.js` and paste the link, ending with a slash:

   ```js
   window.PLASTICBIO_MODEL_URL = "https://teachablemachine.withgoogle.com/models/XXXXXXXXX/";
   ```
4. Commit and push. Netlify redeploys automatically.

To host the model yourself instead, download the exported `model.json`, `metadata.json` and weights into a `model/` folder and set the URL to `"/model/"`.

## Run locally

Browsers block some features on `file://`, so use a local server:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

### 1. Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit: PlasticBio AI website"
git branch -M main
git remote add origin https://github.com/<your-username>/plasticbio-ai.git
git push -u origin main
```

(Create the empty `plasticbio-ai` repository on GitHub first, without a README.)

### 2. Deploy on Netlify

1. In Netlify, choose **Add new site → Import an existing project → GitHub** and pick the repository.
2. Leave the build command **empty**. The publish directory is `.` (already set in `netlify.toml`).
3. Click **Deploy**. Every push to `main` redeploys.

## Project structure

```
index.html     page, styles and classifier logic
config.js      your Teachable Machine model URL
netlify.toml   Netlify settings and security headers
README.md
```

## Responsible use

- Only plastic-waste images and classification results are handled; no personal data is collected.
- Wrong results can cause wrong sorting. Treat predictions as a helper and verify the resin code on the item and your local recycling rules.
- We will not build anything that encourages unsafe plastic disposal or makes unverified environmental claims.

## Roadmap

- **Next 2 weeks:** collect plastic-waste images, develop a basic model, test identification
- **Next 3 months:** improve the model, add Tamil and Hindi, build a working prototype
- **At scale:** more regions, recycling-industry partners, other countries

## Team

Ponsankar S (team leader) · Shruthikaa R (research analyst) · Ashin R (AI/ML developer) · Angelin Kiruba A (software developer) · Sabarivasan M (UI/UX designer and tester)

## Acknowledgements

Plastic-waste statistic from UNEP. AI tools used during the project: ChatGPT (ideas and documentation), Google Colab (coding and testing), Teachable Machine (image classification).
