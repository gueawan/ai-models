# AI Models

Repositori penyimpanan aset model AI (ONNX & TensorFlow.js) yang dipakai untuk fitur pemrosesan media berbasis browser di **AWAN Hub**.

## Daftar Model

### Remove Background
* `selfie_segmenter.onnx` — Segmentasi potret ringan dan cepat.
* `modnet.onnx` — Pemisahan subjek dan latar belakang potret presisi tinggi.
* `rvm_mobilenetv3_fp32.onnx` — *Robust Video Matting* untuk pemisahan subjek yang lebih halus.

### Media Upscaler
* `span4x_128/` (`model.json` & `group1-shard1of1.bin`) — Model *super-resolution* SPAN 4x untuk meningkatkan resolusi gambar/video.

### Video Interpolation
* `rife47_ensemble_True_scale_1_sim.onnx` — Model RIFE v4.7 untuk interpolasi *frame* video.

## Penggunaan

Seluruh model dimuat secara langsung di sisi klien (*client-side*) menggunakan ONNX Runtime Web dan TensorFlow.js tanpa memerlukan kunci API eksternal.
