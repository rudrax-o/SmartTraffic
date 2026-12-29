# SmartTraffic

# AI-Based Smart Traffic Monitoring and Congestion Prediction Using YOLO and Deep Learning

## 1. Project Overview

The **AI-Based Smart Traffic Monitoring and Congestion Prediction System** is a computer vision and deep learning-based application designed to automatically monitor road traffic using recorded traffic videos.

The system uses YOLO (You Only Look Once) for vehicle detection and OpenCV for video processing. It identifies and classifies vehicles such as cars, buses, trucks, and motorcycles. Vehicle tracking algorithms are used to track individual vehicles and calculate vehicle counts.

Based on vehicle counts and road occupancy, the system estimates traffic density and identifies congestion levels as Low, Medium, or High.

The application provides a user-friendly dashboard to visualize traffic information, vehicle counts, congestion levels, and analytical reports.

This project uses publicly available Kaggle datasets and recorded traffic videos. It does not require additional physical hardware or IoT devices.

## 2. Objectives

- To develop an AI-based intelligent traffic monitoring system.
- To detect vehicles automatically from traffic videos.
- To classify vehicles into different categories.
- To track vehicle movements using object tracking algorithms.
- To calculate the number of vehicles passing through a road.
- To estimate traffic density based on vehicle count and road occupancy.
- To identify traffic congestion levels.
- To visualize traffic statistics using an interactive dashboard.
- To predict future traffic congestion using historical traffic data.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| YOLOv8 / YOLO11 | Vehicle detection |
| OpenCV | Video processing |
| ByteTrack | Vehicle tracking |
| PyTorch | Deep learning framework |
| NumPy | Numerical operations |
| Pandas | Dataset processing |
| Matplotlib | Data visualization |
| Streamlit | Web application |
| Scikit-learn | Machine learning and evaluation |

## 4. Dataset

The project uses publicly available datasets from Kaggle.

### Recommended datasets

1. Vehicle Detection Image Set:
   https://www.kaggle.com/datasets/brsdincer/vehicle-detection-image-set

2. Car Object Detection Dataset:
   https://www.kaggle.com/datasets/sshikamaru/car-object-detection

3. Traffic Prediction Dataset:
   https://www.kaggle.com/datasets/iamsouravbanerjee/traffic-prediction-dataset

### Dataset Usage

- Vehicle images are used for training and testing the detection model.
- Recorded traffic videos are used for vehicle tracking and counting.
- Traffic datasets can be used for congestion prediction.
- Dataset images and videos are preprocessed before model development.

Note: Dataset labels, formats and licensing conditions should be verified before use. A suitable annotated video dataset or recorded traffic video is required for tracking and counting experiments.

## 5. System Architecture

The proposed system follows the architecture below:

1. Input Traffic Video / Kaggle Dataset
2. Video Frame Extraction
3. Image Preprocessing
4. Vehicle Detection Using YOLO
5. Vehicle Classification
6. Vehicle Tracking Using ByteTrack
7. Vehicle Counting
8. Traffic Density Estimation
9. Congestion Level Identification
10. Dashboard Visualization

## 6. Project Modules

### Module 1: Dataset Collection and Preprocessing
- Download traffic datasets from Kaggle.
- Load vehicle images and traffic videos.
- Resize and preprocess images.
- Prepare training and testing datasets.

### Module 2: Vehicle Detection
- Apply the YOLO deep learning model.
- Detect vehicles from video frames.
- Draw bounding boxes around detected vehicles.
- Identify vehicle categories.

### Module 3: Vehicle Tracking
- Apply ByteTrack for vehicle tracking.
- Assign unique IDs to detected vehicles.
- Track vehicle movement across consecutive frames.

### Module 4: Vehicle Counting
- Count vehicles crossing a predefined virtual line.
- Calculate total vehicle counts.
- Generate category-wise vehicle statistics.

### Module 5: Traffic Density Estimation
- Calculate vehicle density using vehicle counts and road occupancy.
- Classify traffic density into Low, Medium, and High categories.

### Module 6: Congestion Prediction
- Analyze historical traffic measurements.
- Apply machine learning or LSTM models for future traffic prediction.
- Identify possible congestion conditions.

### Module 7: Dashboard Development
- Develop an interactive Streamlit application.
- Display vehicle counts and classifications.
- Visualize traffic density and congestion levels.
- Generate traffic analysis reports.

## 7. Project Folder Structure

```text
Smart-Traffic-Monitoring-AI/
│
├── dataset/
│   ├── train/
│   ├── valid/
│   ├── test/
│   └── traffic_videos/
│
├── models/
│   ├── best.pt
│   └── yolov8n.pt
│
├── outputs/
│   ├── detected_videos/
│   ├── graphs/
│   └── reports/
│
├── src/
│   ├── train.py
│   ├── detection.py
│   ├── tracking.py
│   ├── counting.py
│   ├── density.py
│   └── prediction.py
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

## 8. Installation and Setup

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
cd Smart-Traffic-Monitoring-AI
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Download the Dataset

Download the required vehicle detection dataset from Kaggle and place it inside the dataset directory.

### Step 5: Train the Model

```bash
python src/train.py
```

### Step 6: Run Vehicle Detection and Tracking

```bash
python src/detection.py
```

### Step 7: Run the Web Application

```bash
streamlit run app.py
```

Open the local URL displayed in the terminal to access the application.

## 9. Example Requirements.txt

```text
ultralytics
opencv-python
numpy
pandas
matplotlib
scikit-learn
streamlit
torch
torchvision
Pillow
```

## 10. Expected Output

The system is expected to generate the following information:

| Parameter | Example Output |
|---|---|
| Total Vehicles | 125 |
| Cars | 75 |
| Motorcycles | 30 |
| Buses | 10 |
| Trucks | 10 |
| Traffic Density | High |
| Congestion Status | Heavy Traffic |

*The values above are illustrative and not actual experimental results.*

### Dashboard Features

- Upload traffic videos.
- Display vehicle detection results.
- Show vehicle classification.
- Display total vehicle counts.
- Show traffic density levels.
- Display congestion analysis.
- Generate statistical graphs and reports.

## 11. Algorithms Used

1. YOLO – Object detection and vehicle classification.
2. CNN – Deep learning-based image feature extraction.
3. ByteTrack – Multi-object tracking.
4. OpenCV – Video frame processing.
5. Random Forest / XGBoost – Optional congestion prediction.
6. LSTM – Optional time-series traffic forecasting.

## 12. Performance Evaluation

The system can be evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Mean Average Precision (mAP)
- Vehicle Counting Accuracy
- Frames Per Second (FPS)
- Congestion Classification Accuracy

## 13. Advantages

- Automatic vehicle detection and counting.
- Reduces manual traffic monitoring effort.
- Supports traffic density estimation.
- Provides visual traffic analysis.
- Uses publicly available datasets.
- Does not require additional physical hardware.
- Can be extended for smart city applications.

## 14. Future Enhancements

- Integration with multiple traffic camera feeds.
- Emergency vehicle detection.
- Automatic number plate recognition.
- Accident detection.
- Traffic signal optimization.
- Advanced traffic flow forecasting.
- Deployment on edge computing devices.

## 15. Applications

- Smart city traffic management.
- Road congestion monitoring.
- Urban traffic analysis.
- Transportation planning.
- Traffic research and analytics.
- Intelligent transportation systems.

## 16. Conclusion

The AI-Based Smart Traffic Monitoring and Congestion Prediction System demonstrates how computer vision and deep learning can be used to analyze traffic conditions automatically. By combining YOLO-based vehicle detection, object tracking, vehicle counting, and traffic density estimation, the system provides useful information about road traffic conditions.

The proposed application offers a dataset-driven, cost-effective solution for final-year engineering students and can be further extended into a more advanced intelligent transportation system.

## 17. Author

**Final Year B.Tech Project**

Department: Computer Science and Engineering / CSM

Project Domain: Artificial Intelligence, Machine Learning and Deep Learning

**Keywords:** Artificial Intelligence, YOLO, Deep Learning, Computer Vision, Vehicle Detection, Vehicle Tracking, Traffic Monitoring, Traffic Density Estimation, Congestion Prediction.



Smart Traffic Monitoring Using AI – Final Year Project
Recommended: 5/5 stars
 AI + Deep Learning + Computer Vision


Smart Traffic Monitoring Using AI is an excellent final-year B.Tech CSE/CSM project. The main objective is to develop an intelligent system that analyzes traffic video footage, detects vehicles, counts vehicles, estimates traffic density, and identifies congestion automatically.

The best part is that students can develop the complete project using existing Kaggle datasets and recorded traffic videos. No physical cameras, IoT sensors, or hardware are required.
1. Project overview




18









Imagine a traffic video containing cars, buses, motorcycles, and trucks.

The AI system will:
1. Detect all vehicles in the video.
2. Identify the type of each vehicle.
3. Count the total number of vehicles.
4. Track vehicle movement.
5. Calculate traffic density.
6. Identify low, medium, and high congestion.
7. Display the results in a dashboard.
2. Main objectives
- Develop an AI-based vehicle detection system.
- Classify vehicles into cars, buses, trucks, and motorcycles.
- Calculate vehicle count automatically.
- Estimate traffic density using vehicle counts and road-region occupancy.
- Identify traffic congestion levels.
- Generate traffic analysis reports and visualizations.
3. Kaggle datasets
You can use the following existing datasets.
Dataset	Purpose	Rating
Vehicle Detection Dataset	Vehicle detection	⭐⭐⭐⭐⭐
Vehicle Classification Dataset	Vehicle type classification	⭐⭐⭐⭐⭐
Traffic Prediction Dataset	Traffic forecasting	⭐⭐⭐⭐⭐
Vehicle Counting Dataset	Vehicle counting	⭐⭐⭐⭐
Useful Kaggle dataset links:
- Vehicle Detection Image Set
- Car Object Detection Dataset
- Traffic Prediction Dataset
- Explore more traffic and vehicle datasets on Kaggle
My recommendation: Start with a vehicle detection image dataset and use recorded traffic videos for testing the complete detection and tracking pipeline. Verify the selected dataset's labels and licence before implementation.
4. System architecture
This is the proposed architecture for the project.
Traffic Video / Kaggle Dataset

Recorded road traffic footage

Video Frame Extraction

OpenCV preprocessing

Vehicle Detection – YOLO

Car, bus, truck, motorcycle

Vehicle Tracking – ByteTrack

Assign unique vehicle IDs

Vehicle Counting

Class-wise counts


Density Estimation

Low / Medium / High



Traffic Monitoring Dashboard

Graphs, vehicle counts, congestion reports


5. Algorithms used
Algorithm	Purpose
YOLOv8 / YOLO11	Vehicle detection
CNN	Image feature extraction
ByteTrack	Vehicle tracking
OpenCV	Video processing
Random Forest	Optional congestion prediction
LSTM	Optional future traffic forecasting
For a strong final-year project, compare YOLOv8 and YOLO11 using the same test videos and evaluate precision, recall, mAP and processing speed. Tracking can be evaluated separately using counting accuracy and ID switches. 
Ultralytics+1

6. Main project modules
Module	Description
Module 1	Dataset loading and preprocessing
Module 2	Vehicle detection
Module 3	Vehicle classification
Module 4	Vehicle tracking
Module 5	Vehicle counting
Module 6	Traffic density estimation
Module 7	Congestion analysis
Module 8	Dashboard and report generation
7. Expected output




15






The application should display:
- Total vehicles detected: 125
- Cars: 75
- Motorcycles: 30
- Buses: 10
- Trucks: 10
- Traffic density: High
- Congestion status: Heavy traffic
These are illustrative output values, not actual experimental results.
8. Software requirements
Component	Technology
Programming language	Python
IDE	Google Colab / VS Code
Deep learning	PyTorch
Detection	YOLO
Video processing	OpenCV
Tracking	ByteTrack
Frontend	Streamlit
Data visualization	Matplotlib / Plotly
Dataset	Kaggle
9. Important research improvement
A basic vehicle detection project is common. To make it more innovative and suitable for a final-year project, I suggest adding:
1. Adaptive traffic density estimation: Estimate congestion using vehicle count and road occupancy rather than just total vehicle count.
2. Vehicle trajectory analysis: Track the movement of each vehicle.
3. Traffic forecasting: Predict traffic congestion for the next 5–15 minutes using historical traffic measurements.
4. Comparative model evaluation: Compare YOLO models under different traffic conditions.
5. Explainable analytics: Show why the system classified a road as highly congested.
One important limitation: a Kaggle image dataset can train vehicle detection, but it cannot by itself establish real-time traffic flow. You need sequential video frames for tracking and counting. Also, ordinary pretrained vehicle classes may not distinguish Indian auto-rickshaws correctly without additional training data. 
Ultralytics+1

10. Suggested final project title
Recommended title
AI-Based Smart Traffic Monitoring and Congestion Prediction Using YOLO and Deep Learning

Project scope: Vehicle detection + classification + tracking + counting + traffic density estimation + congestion prediction.

Difficulty: Advanced

Dataset requirement: Existing public datasets and recorded videos.

Hardware requirement: No additional hardware required.

Application: Python-based web dashboard.

11. How I suggest implementing this for students
I recommend developing it in three stages:
- Stage 1: Train and evaluate the vehicle detection model using Kaggle data.
- Stage 2: Implement tracking, counting and congestion estimation using traffic videos.
- Stage 3: Build a Streamlit dashboard with video upload, annotated video output, graphs and reports.
For reference, see the Ultralytics vehicle tracking documentation and vehicle counting implementation guide.

One question: Do you want students to train their own YOLO model using Kaggle datasets, or use a pretrained YOLO model and concentrate on building the complete traffic monitoring application?
