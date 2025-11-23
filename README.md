A real-time event and people detection system built using YOLOv8, OpenCV, and Tkinter, designed to enhance public safety during crowded events by detecting people, crowds, and movements from images and videos.

PROJECT OVERVIEW

This project provides a simple desktop application that performs deep learning–based detection of people or crowds from both images and video streams.
It uses a custom-trained YOLOv8 model to identify individuals and count them in real-time. The GUI built with Tkinter allows easy interaction without needing command-line operations.

🚀 Features

Custom YOLOv8 Model Integration
Loads and runs a trained YOLOv8 model (best.pt).

Image Detection
Upload an image and detect people with bounding boxes and counts.

Video Detection
Run real-time detection on video files with continuous tracking.

Training Graph Visualization
Display the YOLOv8 model training results (loss, accuracy curves).

User-Friendly GUI
Tkinter interface requiring no technical background.

🛠️ Tech Stack

Python 3.x

YOLOv8 (Ultralytics)

OpenCV

NumPy

Tkinter

📂 Project Structure
├── Main.py                     # Main application script
├── yolov8_model/
│   ├── best.pt                 # Trained YOLOv8 model
│   └── results.png             # Training performance graphs
├── Images/                     # Test images
├── Video/                      # Test videos
└── README.md                   # Documentation

▶️ How It Works

Launch the application

Click "Generate & Load YOLOv8 Model"

Choose:

Image detection

Video detection

View real-time detection with bounding boxes

Optionally open the training graph

📸 Screenshots / Demo (Optional)

Add screenshots of your GUI, detection outputs, and training graphs here.

⚙️ Installation & Setup
1. Install Dependencies
pip install ultralytics opencv-python numpy matplotlib

2. Ensure Model Files Exist

Place your YOLOv8 model inside:

yolov8_model/best.pt

3. Run the Application
python Main.py

📦 YOLOv8 Model

This project uses a custom-trained YOLOv8 model specialized for:

Person detection

Crowd detection

You can retrain your own model using:

yolo train model=yolov8n.pt data=data.yaml epochs=50 imgsz=640

🎯 Use Cases

Event crowd monitoring

Public safety and surveillance

People counting systems

Smart city CCTV analytics

🤝 Contributing

Pull requests are welcome!
If you want to add new features (tracking, alerts, edge deployment), feel free to fork the repo.
