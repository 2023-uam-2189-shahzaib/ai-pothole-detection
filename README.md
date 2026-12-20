# AI Pothole Detection

A Google Colab notebook that detects potholes in road/CCTV images, segments them, estimates depth and severity, and asks a vision model to check for missed potholes and false positives.

**Notebook:** [`AI_Pothole_Detection_FULL_FIXED_Run.ipynb`](AI_Pothole_Detection_FULL_FIXED_Run.ipynb)

> Honest scope note: this notebook is the **inference / demo run** (the "FULL_FIXED" run from Google Drive). It loads an already-trained YOLO model and runs the full pipeline — it does **not** retrain the model. Run all cells in order in Colab.

## Pipeline

| Stage | Component | What it does |
|---|---|---|
| Detection | Fine-tuned YOLO (`best_finetuned_pothole.pt`) | Finds potholes (confidence / IoU / image-size settings are in the notebook) |
| Segmentation | SAM 2.1 (tiny checkpoint) | Segments each detected pothole from the YOLO box + center point |
| Depth | Depth Anything V2 Small + Depth Anything V2 Metric Outdoor Small | Relative and metric depth maps; pothole depth is estimated from the median depth inside the mask vs. the surrounding road ring |
| Severity | Rule-based heuristic | `SEVERE` if estimated depth >= 0.20 m, `MODERATE` if >= 0.10 m, otherwise `MINOR` |
| Review | Groq vision model (`qwen/qwen3.6-27b`) | Counts only missed potholes and false positives (returns two integers as JSON); it does not correct the detections |
| Interface | Gradio (single merged interface) | Live Camera and Upload Image tabs; the final cell launches it |

## Reported result

- **Retrained / fine-tuned YOLO model: mAP50 = 0.677.**
- Please read this number honestly: 0.677 is the metric reported from the retraining/evaluation of the model. This inference notebook does not recompute mAP — it loads the trained weights and demonstrates the pipeline, so the notebook itself is not proof of the metric.
- Saved demo run in the notebook (one demo image, not a benchmark): 1 pothole detected, YOLO confidence 0.58, SAM score 0.944, size 74 x 86 px, segmented area 6,064 px, estimated depth 0.176 m (17.6 cm), classified `MODERATE`.

## Model weights (link note)

The trained weights are **not committed to this repository**.

- File: `best_finetuned_pothole.pt`
- Location: Google Drive, `AI_Pothole_Detection/best_finetuned_pothole.pt`
- Path the notebook expects in Colab: `/content/drive/MyDrive/AI_Pothole_Detection/best_finetuned_pothole.pt`
- The Drive file is currently restricted to the owner, so there is no public download link in this repo. If you have the weights, place the file at the path above (or edit `MODEL_PATH` in the notebook) before running.
- SAM 2.1 and Depth Anything V2 checkpoints are downloaded by the notebook from their official sources and cached under `AI_Pothole_Detection/cache/` in Drive.

## How to run

1. Open `AI_Pothole_Detection_FULL_FIXED_Run.ipynb` in Google Colab (a GPU runtime such as T4 is recommended).
2. Put `best_finetuned_pothole.pt` in your Drive at `MyDrive/AI_Pothole_Detection/` as described above.
3. Add your own Groq API key as a Colab Secret named `GROQ_API_KEY` (key icon in the Colab sidebar). The notebook reads it from Colab Secrets / the environment — never hardcode a key in the notebook and never commit one to Git. Without a working key, the Groq review step may be unavailable while the rest of the pipeline still runs.
4. Run all cells in order. The final cell launches the single Gradio interface.

## Limitations

- **No camera calibration:** focal length and principal point are not set in the notebook, so pothole width, length, and area are reported in **pixels**, not real-world size.
- **Depth is an estimate:** it comes from monocular depth models (relative + metric) and a road-reference median difference. It is not measured depth and is not validated against ground-truth measurements in this notebook.
- **Severity is a heuristic:** the 0.10 m / 0.20 m thresholds are simple rules, not an engineering standard.
- **Detection quality is moderate:** mAP50 0.677 means missed potholes and false positives will happen. The Groq checker only counts them; it does not fix them.
- **Colab/Drive-specific:** paths, Drive mounting, and caching assume Google Colab. Some cells use `exec(...)` blocks to preserve indentation in the Colab editor.
- The Gradio share link in the saved notebook output was temporary and is not a permanent deployment.

## Secrets

No API keys or other secrets are included in this repository. Keys must be supplied through Colab Secrets or environment variables.

## Files

- `AI_Pothole_Detection_FULL_FIXED_Run.ipynb` — full inference/demo notebook (YOLO + SAM 2.1 + Depth Anything V2 + Groq review + Gradio)
- `README.md` — this file
