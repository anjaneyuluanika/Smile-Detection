# Smile Detection Project

## How to Run the Project

### 1. Install Python Dependencies
Make sure you have Python 3.12 installed. Install all required packages using:

```
pip install -r requirements.txt
```

### 2. Train the Model (Optional)
If you want to retrain the model, run:

```
python train_model.py
```

This will generate a new `model.h5` file.

### 3. Run Smile Detection
To start smile detection using your webcam:

```
python detect_smile.py -c haarcascade_frontalface_default.xml -m model.h5
```

To use a video file instead of webcam:

```
python detect_smile.py -c haarcascade_frontalface_default.xml -m model.h5 -v path_to_video.mp4
```

### 4. Project Structure
- `detect_smile.py`: Main script for real-time smile detection
- `train_model.py`: Script to train the smile detection model
- `model.h5`: Pre-trained model file
- `haarcascade_frontalface_default.xml`: Face detection cascade
- `lenet/`: Custom neural network and preprocessing modules

### 5. Notes
- Make sure your webcam is connected if using real-time detection.
- All dependencies are listed in `requirements.txt`.
- If you encounter errors about missing packages, re-run the pip install command above.
