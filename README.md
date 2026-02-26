# Automated Optical Inspection for iPhone User Side Glass Logo

## ⚠️ Confidential / Proprietary
This repository contains a public summary only. The full implementation and training data are confidential and are maintained in a private repository.

Segmentation-based AOI system for inspecting the **iPhone user-side glass Apple logo region**, designed to handle
**reflective** and **low-contrast** surfaces with robust defect localization and classification.  

> Note: Training/evaluation media and some deployment specifics are omitted due to data confidentiality.  

## Highlights
- **Deep learning segmentation** focused on the logo region to detect subtle defects.  
- Robust handling of **lighting/view-angle variation** via augmentation + production validation.  
- **Python** implementation (PyTorch + OpenCV) with optional ONNX runtime for deployment.  
- Optional **C# WPF UI** (operator-friendly) calling the Python backend.

---

Project Demo:

https://drsaqibbhatti.com/projects/iphone-logo-inspection.html


## Python backend (FastAPI)

### 1) Setup
```bash
cd python
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```


This template supports:
- **binary segmentation** (defect vs background), or
- **multi-class segmentation** (background + defect types).

### 3) Run server
```bash
python -m src.server --config config.yaml
```

Endpoints:
- `GET /health`
- `POST /inspect` (multipart `file`), optional query `return_overlay=true`

### 4) Offline batch inference
```bash
python -m src.cli_infer --config config.yaml --source path/to/images --out outputs --save_overlay
```

Outputs:
- `*_mask.png` (predicted mask)
- `*_overlay.jpg` (optional visualization)
- `results.jsonl` (per-image summary: defect pixels, bounding boxes from mask components)

---

## C# WPF UI
A minimal WPF UI is included:
- captures camera frames (OpenCvSharp)
- sends frames to `/inspect`
- shows overlay preview

Open `csharp/LogoAoiUi.sln` in Visual Studio and run.
