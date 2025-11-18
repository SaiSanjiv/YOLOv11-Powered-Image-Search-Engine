# YOLOv11 Image Search Project

A simple and easy-to-understand project that uses **YOLOv11** to detect objects in images and lets you **search** for images based on detected classes.

This is a **image-search project** made using:

* Python
* Streamlit
* YOLOv11 (Ultralytics)
* OpenCV
* PIL

The app can:

* Detect objects in all images inside a folder
* Save metadata (what objects are in each image)
* Search images based on object types
* Show images in a clean grid layout
* Draw bounding boxes on matching objects

---

## Project Structure

```
project/
│
├── app.py                 # Main Streamlit application
├── src/
│   ├── inference.py       # YOLO model code
│   ├── utils.py           # File handling + metadata
│   ├── config.py          # Configuration
│   └── __init__.py
│
├── images/                # Your input images
├── processed/             # Auto-generated metadata
└── README.md
```

---

## How to Run

### 1. Install dependencies

```
pip install ultralytics streamlit pillow opencv-python
```

### 2. Run the Streamlit app

```
streamlit run app.py
```

### 3. The app will open at:

```
http://localhost:8501
```

---
## Example Metadata

Each image stores information like:

```
{
  "image_path": "images/car1.jpg",
  "detections": [
      {"class": "car", "confidence": 0.95, "bbox": [10,20,200,250]}
  ],
  "class_counts": {"car": 1}
}
```

---

## Screenshots 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fe3170cc-1806-4541-aeaa-317070a01c98" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5757bdbe-8e81-4bf7-94f3-8da131fe8194" />




