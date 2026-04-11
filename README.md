👤 My Face Recognizer

A personalized face recognition system that detects only your face and marks everyone else as "Unknown" — built with Python and OpenCV.

✨ Features



🧠 Trains on your face using LBPH algorithm

🟢 Green box = Your face detected!

🔴 Red box = Unknown person

📸 Auto-captures only when YOUR face is detected

🔔 Beep alert on detection

🔁 Retrain anytime by pressing R



🖥️ How It Works

collect\_faces.py  →  Captures 50 photos of your face

train\_and\_detect.py  →  Trains model + runs live detection

🛠️ Tech Stack

ToolPurposePython 3.xCore languageOpenCVCamera, detection, drawingLBPH RecognizerFace recognition algorithmHaar CascadeFace localizationthreadingNon-blocking sound

📦 Installation

bashgit clone https://github.com/rs9313399-dot/my-face-recognizer.git

cd my-face-recognizer

pip install opencv-contrib-python

🚀 Usage

Step 1 — Collect your face data (only once):

bashpython collect\_faces.py

Sit in front of camera, move your face slightly, smile — it captures 50 photos!

Step 2 — Train and run:

bashpython train\_and\_detect.py

⌨️ Controls

KeyActionQQuitSManual screenshotRRetrain model

📁 Output



my\_face\_data/ — your training photos

my\_face\_model.yml — trained model file

captured\_faces/ — auto-saved detections



👨‍💻 Author

rs9313399-dot — B.Tech CS Student

