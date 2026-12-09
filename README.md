# 🌿 Plant Disease Detection System

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Project Overview

A desktop-based plant disease detection application developed
using Python and digital image processing techniques.

The system detects potential disease symptoms on plant leaves,
separates the leaf from its background, calculates affected
areas, and generates detailed Excel reports.

This project was developed as part of a Computer Engineering
Image Processing course at Necmettin Erbakan University.

## ✨ Features

- Automatic background removal using GrabCut
- Manual region of interest (ROI) selection
- Leaf segmentation
- Leaf stem removal
- HSV and LAB color space analysis
- Brown, yellow, dark and whitish lesion detection
- Morphological image processing
- Noise reduction
- 8-connected component analysis
- Pixel-based area calculation
- Disease percentage estimation
- Red highlighting of detected regions
- Interactive graphical user interface
- Excel report generation with embedded images
- Automatic saving of analysis results

## 🛠️ Technologies

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| OpenCV | Digital image processing |
| NumPy | Numerical and pixel operations |
| Tkinter | Graphical user interface |
| Pillow | Image visualization |
| OpenPyXL | Excel report generation |
| Pathlib | File and directory management |
| Datetime | Timestamp management |

## ⚙️ Image Processing Pipeline

1. Image acquisition
2. Background removal using GrabCut
3. Leaf segmentation
4. Leaf stem removal
5. Median filtering
6. HSV and LAB color conversion
7. Color-based disease symptom detection
8. Binary mask combination
9. Morphological operations
10. Connected component analysis
11. Pixel-based area calculation
12. Result visualization
13. Excel report generation

## 📊 Disease Percentage Calculation

Disease Percentage = (Affected Leaf Area / Total Leaf Area) × 100

The affected area and total leaf area are calculated
by counting non-zero pixels in binary masks.

## 🖥️ Application Interface

The application provides four visualization panels:

- Original Image
- Leaf Mask
- Disease Mask
- Disease Detection Result

It also displays:

- Total leaf area
- Detected affected area
- Disease percentage
- Analysis status

The current graphical user interface is in Turkish.

## 📁 Project Structure

plant-disease-detection/
├── main2.py
├── bitkiler/
├── sonuclar/
├── requirements.txt
├── README.md
└── .gitignore

## 🚀 Installation
## 📸 Application Screenshots

### Main Interface
![Main Interface](screenshots/interface.png)

### Healthy Leaf Analysis
![Healthy Leaf](screenshots/healthy_leaf.png)

### Diseased Leaf Analysis
![Diseased Leaf](screenshots/diseased_leaf.png)

### Excel Report
![Excel Report](screenshots/excel_report.png)
Install the required dependencies:

    pip install -r requirements.txt

Run the application:

    python main2.py

Python with Tkinter support is required.

## 📖 Usage

1. Launch the application.
2. Select a plant leaf image.
3. Select the leaf region manually if necessary.
4. Start the analysis.
5. Examine the detected regions and calculated areas.
6. Export the results to an Excel report.

## 📄 Generated Outputs

Each exported analysis includes:

- Original image
- Leaf segmentation mask
- Disease detection mask
- Highlighted result image
- Excel analysis report

## ⚠️ Limitations

- Detection is based on color thresholds.
- Lighting conditions may affect the results.
- Natural leaf discoloration may cause false detections.
- Complex backgrounds may reduce segmentation accuracy.
- The system primarily analyzes a single leaf.
- Area measurements are expressed in square pixels.
- The system does not classify specific disease types.
- Results are estimates, not definitive agricultural diagnoses.

## 🔮 Future Improvements

- Real-time camera integration
- Machine learning-based disease classification
- Deep learning-based leaf segmentation
- Multiple leaf detection
- Physical area measurement with calibration
- Mobile and web application integration
- Multilingual user interface

## 🎓 Academic Purpose

This project demonstrates the practical application of
digital image processing techniques in agricultural
image analysis.

## Developers

- Duygu İrem Nigar – Computer Engineering Student
- Maviye Türköz – Computer Engineering Student

## Academic Information

- University: Necmettin Erbakan University
- Department: Computer Engineering
- Course: Digital Image Processing
- Academic Year: 2026–2027