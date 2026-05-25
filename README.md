# Real-Time GPU Image Filters

A real-time, GPU-accelerated image filtering app with a modern Qt GUI. It supports multiple GPU backends (CuPy preferred, PyCUDA optional) and a CPU fallback, so it runs even without CUDA drivers.

## Features
- Real-time camera or video file processing
- Multiple filters with adjustable parameters:
  - Gaussian Blur (kernel size, sigma)
  - Sobel Edge Detection
  - Bilateral Filter (radius, sigma_color, sigma_space)
  - Color Temperature (warm/cool)
  - Emboss
  - Sharpen
  - Grayscale
  - Brightness/Contrast (alpha/beta)
- Presets: Beauty, Artistic, Edge_Enhancement, Cinematic, SharpenAndTone
- Performance overlay and metrics (FPS, processing time, GPU memory via NVML if available)
- Threaded capture/processing for low latency

## Architecture
- `src/filter_manager.py`
  - Chooses backend automatically: CuPy -> PyCUDA -> CPU
  - Manages active filter pipeline and presets
  - Tracks performance statistics
- `src/gpu_filters_cupy.py`
  - CuPy-based implementations for filters using GPU arrays and cp.ndimage
- `src/gpu_filters.py`
  - PyCUDA backend with custom CUDA kernels (optional)
- `src/video_processor.py`
  - Multi-threaded capture and filter application pipeline
  - Queues to decouple capture from processing
- `src/gui_application.py`
  - PyQt5 GUI, controls for filters, parameters, and performance view
- `kernels/cuda_kernels.cu`
  - CUDA kernels used by the PyCUDA backend
- `main.py`
  - Entry point, environment checks, GUI start

## Requirements
- Python 3.8+
- Core:
  - numpy, opencv-python, PyQt5, pillow, matplotlib
- GPU (choose appropriate):
  - CuPy: install a wheel matching your CUDA, e.g. cupy-cuda12x
  - Optional: pycuda (if you want the PyCUDA backend)
- Metrics (optional): pynvml, psutil

Install base dependencies:
```bash
pip install -r requirements.txt
```

CuPy note: pick the package matching your CUDA version, e.g. for CUDA 12.x:
```bash
pip install cupy-cuda12x
```
For other CUDA versions see CuPy docs.

Optional PyCUDA:
```bash
pip install pycuda
```

## Run
- From the project root:
```bash
python real_time_gpu_filters/main.py
```
- Or via console script after installing the package (editable install recommended):
```bash
pip install -e .
gpu-filters
```

## Using the App
- Click “Start Camera” to process live video, or “Load Video” to select a file.
- Add filters from the Filters tab:
  - Gaussian Blur: set kernel size and sigma, click Apply
  - Color Temperature: move slider, click Apply
  - Bilateral Filter: set radius, click Apply
  - Edge/Emboss/Sharpen/Grayscale: toggle buttons to add
  - Brightness/Contrast: adjust sliders, click Apply
- Clear All Filters removes the current pipeline.
- Performance tab shows FPS, GPU usage/memory (if NVML available), and per-filter times.

## Notes and Tips
- Backend priority: CuPy -> PyCUDA -> CPU. If GPU libs are missing, the app continues on CPU.
- Camera settings target 1080p@60 FPS; adjust in `video_processor.py` if needed.
- For best performance, use a recent NVIDIA GPU with matching CUDA/CuPy build.

## Development
- Lint/type-check (example):
```bash
python -m pip install ruff mypy
ruff check .
```
- Package install for development:
```bash
pip install -e .
```

## License
MIT
