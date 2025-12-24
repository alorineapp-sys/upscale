# AI Models for On-Device Photo Restoration

This repository contains **quantized TensorFlow Lite (TFLite) models** and
supporting metadata used for **on-device photo enhancement** in a mobile app.

All inference runs **entirely on the user’s device**.

---

## Goals

- Zero server-side image processing
- No user photos stored or uploaded
- Optimized for mobile NPUs / GPUs
- Safe to use in free, ad-free apps
- Designed for long-term maintainability

---

## What This Repository Contains

### 📦 Models
- Face restoration (CodeFormer – INT8)
- Super-resolution (Real-ESRGAN – INT8)
- Old photo repair models (INT8)

All models are:
- Quantized for mobile execution
- Intended for TensorFlow Lite / LiteRT
- Downloaded dynamically via Firebase ML Model Downloader

### 📄 Metadata
Each model folder may include a `manifest.json` describing:
- Model purpose
- Input size
- Quantization type
- Recommended usage parameters

These files are **documentation and reference only**.

### 🧩 Recipes
JSON files describing **logical restoration pipelines**.
They define the order of operations (e.g. repair → face → upscale).

Recipes act as a **source of truth** and are mirrored into Firebase Remote Config.

---

## What This Repository Does NOT Contain

- Android application code
- Firebase configuration files
- API keys or secrets
- Device detection or tiering logic
- User data of any kind

Those belong in the app repository.

---

## How Models Are Used

1. Models are versioned and released via GitHub Releases
2. Selected models are uploaded to Firebase ML Model Hosting
3. The mobile app downloads models on demand
4. Execution happens locally using NNAPI / GPU delegates
5. Firebase Remote Config controls *when* and *how* models are used

---

## Privacy

- No images are uploaded to servers
- No inference happens in the cloud
- No personal data is stored in this repository

This repo contains **model assets only**.

---

## Versioning

- Models are versioned using GitHub Releases
- Older versions remain available for rollback
- App logic should never rely on raw file URLs

---

## Intended Audience

This repository is intended for:
- Mobile developers
- ML engineers preparing models for edge devices
- Contributors maintaining model assets

It is **not** a general-purpose ML library.

---

## License

Model licenses depend on their original sources.
Please review individual model origins before redistribution.

