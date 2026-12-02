# AI Models

Kumpulan aset model ONNX dan TensorFlow.js yang dipakai buat fitur media tools di **AWAN Hub** (jalan full di browser tanpa API key).

## Daftar Model

### Background Removal
- `selfie_segmenter.onnx` — Potret ringan & cepat
- `modnet.onnx` — Potret & objek umum
- `rvm_mobilenetv3_fp32.onnx` — Video background removal

### Media Upscaler (4x)
- `span4x_128/` — Mode cepat (default, aman buat foto & video)
- `esrgan_medium_4x/` — Mode detail tinggi (khusus foto)

### Video Interpolation
- `rife47_ensemble_True_scale_1_sim.onnx` — RIFE v4.7 buat nambah kehalusan frame

## Base URL
```text
[https://raw.githubusercontent.com/gueawan/ai-models/main/](https://raw.githubusercontent.com/gueawan/ai-models/main/)<nama-file-atau-folder>
