# Automated 2D FFT-Based Periodicity Detection in LIPSS Images

This project automates the detection and measurement of **Laser-Induced Periodic Surface Structures (LIPSS)** using **YOLOv8** for object detection and **2D Fourier Transform (FFT)** for periodicity analysis.  
It eliminates manual cropping and measurement, providing a scalable and reproducible workflow for nanostructure characterization.

---

## 🚀 Features
- Automatic detection of **LIPSS surface** and **scale bar** from microscopy images.
- Pixel-to-micrometer scaling based on detected scale bar.
- Automated **2D FFT analysis** to compute periodicity.
- FFT magnitude spectrum with spatial frequency axes (µm⁻¹).
- Reproducible and bias-free results in real units (e.g., nanometers).

---

## 📂 Project Structure
├── images/ # Dataset images
├── labels/ # YOLO annotations
├── train_yolo.py # Training script for YOLOv8
├── predict_fft.py # Inference + FFT pipeline
├── main.py # Entry point for automated analysis
├── fft_periodicity.py # Converts pixel spacing to µm
├── remap_labels.py # Preprocessing utility
├── split_dataset.py # Dataset split utility
├── yolov8n.pt # Trained model weights
└── requirements.txt # Python dependencies

---

▶️ Usage

Place your microscopy images in the images/ folder.

Run the main pipeline:

python main.py --image_path images/sample.jpg --scale 50


--scale = known scale bar value in µm (e.g., 50 µm).

Output:

Cropped LIPSS region

FFT magnitude spectrum (scaled)

Estimated periodicity in nanometers

📊 Results

Automatic detection and cropping of scale bar & LIPSS.

FFT spectrum visualization.

Example output: periodicity ≈ 248 nm.

📖 Background

LIPSS are nanoscale ripples formed on materials irradiated with ultrafast lasers.

They are useful in surface engineering, optics, and sensing.

This project leverages deep learning + frequency domain analysis for accurate, automated measurement.

🧩 Future Scope

Extend to multi-scale periodicity analysis.

Improve FFT diagram efficiency.

Deploy as a web-based application.

👥 Author

Bhavik Kumar (IIT Kanpur, Dept. of Chemistry)

📜 Reference

Khalil, B., & Alnaser, A. (2024). LIPSS formation on Ni surface using mixed near-infrared laser beam harmonics.
J. Phys.: Conf. Ser. 2751 012029. DOI:10.1088/1742-6596/2751/1/012029
